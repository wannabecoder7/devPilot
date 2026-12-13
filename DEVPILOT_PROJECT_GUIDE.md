# DevPilot — Project Guide

> Source: https://github.com/Aestheticsuraj234/devPilot (analysed from the repo's code, not a README — the repo has none).
> Where something is inferred rather than seen in code, it is marked *(inferred)*.

## 1. What is DevPilot?

DevPilot is an **AI chat-with-your-codebase** app. A user signs in with GitHub, picks one of their repositories, and DevPilot **indexes** its source code into a vector database. The user can then ask natural-language questions ("where is auth handled?", "how does indexing work?") and get **streamed answers grounded in the actual code, with file citations**.

The technique behind it is **RAG (Retrieval-Augmented Generation)**:

1. **Ingest**: fetch repo files from GitHub → filter → chunk → embed → store in pgvector.
2. **Retrieve**: embed the question → similarity search (top 8 chunks, filtered to that repo).
3. **Generate**: send the retrieved code + question to an LLM, stream tokens back to the browser.

## 2. Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui + Base UI, TanStack React Query, Streamdown (markdown/code rendering), Recharts, next-themes |
| Backend | Java 21, Spring Boot 4.1, Spring MVC, Spring Data JPA, Spring Security (OAuth2 client), Spring Actuator, Lombok |
| AI | Spring AI 2.0 — OpenAI chat + embedding models, `ChatClient` streaming, `VectorStore` abstraction, `TokenTextSplitter` |
| Database | PostgreSQL 16 with the **pgvector** extension (relational data and embeddings in one DB) |
| Infra | Docker Compose (`pgvector/pgvector:pg16`, init SQL enabling `vector`, `hstore`, `uuid-ossp`) |
| Auth | GitHub OAuth2 login, server-side session, GitHub access token encrypted at rest |

Language mix (GitHub): ~340 KB TypeScript, ~70 KB Java.

## 3. Architecture

```
 Browser (Next.js)                         Spring Boot API                         External
 ┌───────────────────┐   REST + SSE    ┌──────────────────────────┐
 │ Login / Dashboard │ ──────────────▶ │ AuthController           │ ◀──OAuth2──▶  GitHub OAuth
 │ Repo list/status  │                 │ RepoController           │ ───────────▶  GitHub REST API
 │ Chat UI (stream)  │ ◀── tokens ──── │ ChatController (SSE)     │
 └───────────────────┘                 │                          │
                                       │ IndexingService (@Async) │ ───embed───▶  OpenAI
                                       │ CodeContextRetriever     │ ───chat────▶  OpenAI
                                       └────────────┬─────────────┘
                                                    ▼
                                         PostgreSQL + pgvector
                                         (users, repos, chats, vectors)
```

### Backend package layout (`backend/src/main/java/devPilot/backend`)

| Package | Responsibility |
|---|---|
| `config/` | `SecurityConfig` (filter chain, `/api/**` authenticated), `CorsConfig`, `CryptoConfig` (`TextEncryptor` bean), `AppConfig` (async executors etc.) |
| `controllers/` | `AuthController`, `RepoController`, `ChatController` |
| `dto/` | Request/response records (`ChatMessageRequest`, `CitationDto`, `IndexStatusResponse`, …) |
| `entity/` | JPA entities: `User`, `Repository`, `ChatSession`, `ChatMessage`; enums `IndexStatus`, `MessageRole` |
| `repository/` | Spring Data JPA repositories |
| `security/` | `GithubOAuth2UserService`, `AppUserPrincipal`, `CurrentUser` |
| `services/` | `UserService`, `RepoService`, `ChatService` |
| `services/github/` | `GithubApiClient` (tree + file content), `GitHubRateLimiter` |
| `services/indexing/` | `IndexingService`, `CodeFileFilter`, `CodeChunker` |
| `services/ai/` | `CodeContextRetriever`, `ChatPromptBuilder`, `ChatStreamHandler`, `CitationMapper`, `RagSettings` |
| `exceptions/` | `GlobalExceptionHandler` + `BadRequest/NotFound/Unauthorized` exceptions |

### REST API (from controllers)

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/auth/login-url` | Public; returns GitHub login URL |
| GET | `/api/repos/{id}` | Repo details |
| POST | `/api/repos/{id}/index` | Start async indexing |
| GET | `/api/repos/{id}/status` | Indexing progress (files processed / total, chunk count, status, error) |
| POST | `/api/chat/sessions` | Create chat session for a repo |
| GET | `/api/chat/sessions` · `/{id}` | List sessions / get one with messages |
| POST | `/api/chat/sessions/{id}/messages` | Send a question; returns an **SSE stream** |

### Frontend (`client/`)

- Routes: `/` (landing), `/login`, `/auth/callback`, `/dashboard` (+ `overview`, `settings`), `/chat/[repoId]`.
- `lib/stream-chat.ts` — hand-written **SSE client** using `fetch` + `ReadableStream`; parses `user_message`, `token`, `assistant_message`, `done` events (needed because `EventSource` can't POST).
- `hooks/` — React Query hooks (`use-auth`, `use-repos`, `use-chat`); `providers/require-auth.tsx` guards protected pages.
- `components/chat/` — chat view, composer, sidebar, markdown renderer, **citation chips**, indexing-progress state.

## 4. Key technical flows (good interview material)

### 4.1 Indexing pipeline (`IndexingService`)
- `startIndexing` marks repo `INDEXING` (rejects if already running → idempotency/guard against double runs), then `indexAsync` runs on a dedicated `@Async("indexingExecutor")` pool so the HTTP call returns immediately.
- Fetches the Git tree via GitHub API using the **user's own OAuth token** (decrypted on demand), so private repos the user can access work.
- `CodeFileFilter` keeps only source/config/doc extensions (~50), skips `node_modules`, `dist`, `build`, `target`, `.git`, lock files, dotfiles, and files > 100 KB (configurable `app.indexing.max-file-bytes`).
- `CodeChunker` prefixes each file with `// File: path`, splits with Spring AI `TokenTextSplitter` (~800 chars ≈ 200 tokens), and attaches metadata: `repoId`, `filePath`, `language`, `chunkIndex`.
- Chunks are embedded and written to pgvector in **batches of 32**; progress is persisted every 5 files so the UI can poll `/status`.
- **Re-indexing** first deletes the repo's existing vectors by metadata filter, so results never go stale or duplicate.
- Per-file failures are logged and skipped (one bad file doesn't fail the run); whole-run failures mark the repo `FAILED` with an error message.
- `GitHubRateLimiter` adds a small delay (default 50 ms) between GitHub calls to avoid secondary rate limits.

### 4.2 Retrieval + generation (`services/ai`)
- `CodeContextRetriever` runs a similarity search with `topK = 8` and a **metadata filter on `repoId`**, giving per-repo isolation inside one shared vector table.
- `ChatPromptBuilder` uses a strict system prompt: answer **only** from the provided context, say "unsure" if insufficient, cite file paths — reduces hallucination.
- `ChatStreamHandler` streams model output with Spring AI `ChatClient.stream()` (reactive `Flux`) and forwards each token via `SseEmitter` (180 s timeout). On completion it persists the assistant message **with citations (JSON)** and emits `assistant_message` + `done`.
- `CitationMapper` turns retrieved documents' metadata into `CitationDto`s, de-duplicated, shown as chips in the UI.

### 4.3 Auth & security
- GitHub OAuth2 login via Spring Security; `GithubOAuth2UserService` upserts the user.
- GitHub access token is **encrypted at rest** with Spring's `TextEncryptor` (password + salt from config), decrypted only when calling GitHub.
- `/api/**` requires authentication; session-based, CORS configured for the Next.js origin. Repo/session queries are scoped by `userId` (e.g. `findByIdAndUserId`) to prevent cross-user access.
- Centralised error handling via `GlobalExceptionHandler`.

## 5. Running locally *(inferred from the repo files — no README exists)*

```bash
# 1. Database
docker compose up -d                 # pgvector on localhost:5433, db "devpilot"

# 2. Backend (Java 21)
cd backend
./mvnw spring-boot:run               # needs application config for:
                                     #   - spring.datasource (jdbc:postgresql://localhost:5433/devpilot)
                                     #   - GitHub OAuth client id/secret
                                     #   - OpenAI API key
                                     #   - app.token-encryptor-password / app.token-encryptor-salt

# 3. Frontend
cd client
npm install && npm run dev           # http://localhost:3000
```

The backend `application.yml/properties` is not in the public repo (likely git-ignored), so the exact property names above are partly inferred.

## 6. Resume material

### One-line description
**DevPilot** — Full-stack RAG application that lets developers chat with any of their GitHub repositories and get streamed, citation-backed answers about the code.

### Resume bullets (pick 3–5; keep numbers only if you can honestly back them up)

- Built **DevPilot**, a full-stack AI code-assistant (Next.js 16/React 19/TypeScript + Spring Boot 4/Java 21) that answers natural-language questions about a user's GitHub repositories using **Retrieval-Augmented Generation**.
- Designed an **async indexing pipeline** that pulls repo trees via the GitHub API, filters and token-chunks source files, embeds them with OpenAI via **Spring AI**, and stores vectors in **PostgreSQL/pgvector** in batches with persisted progress tracking and rate limiting.
- Implemented **per-repository semantic retrieval** (top-8 similarity search with metadata filtering) and a grounded prompt strategy that restricts answers to retrieved context and returns **file-level citations**.
- Delivered **real-time token streaming** from the LLM to the browser using Spring `SseEmitter` and a custom `fetch`/`ReadableStream` SSE client in React, with chat history persisted in PostgreSQL.
- Secured the app with **GitHub OAuth2** login and session auth, **AES-encrypted storage of GitHub access tokens** (Spring `TextEncryptor`), and user-scoped data access across all endpoints.
- Containerised the database with **Docker Compose** (pgvector image + init scripts) for one-command local setup.

### Skills / keywords for the resume skills section
Java 21, Spring Boot, Spring AI, Spring Security (OAuth2), Spring Data JPA, REST, Server-Sent Events, PostgreSQL, pgvector, RAG, vector embeddings, OpenAI API, Next.js, React, TypeScript, Tailwind CSS, TanStack Query, Docker, GitHub API.

## 7. Likely interview questions (and where the answer lives)

| Question | Where to look |
|---|---|
| Why RAG instead of fine-tuning or pasting the whole repo into the prompt? | Context limits, cost, freshness (re-index) — `IndexingService` / `CodeContextRetriever` |
| How do you chunk code, and what are the trade-offs? | `CodeChunker` — token splitter, ~200 tokens, file path header + metadata; no AST-aware splitting (known limitation) |
| How do you isolate one repo's vectors from another's? | `repoId` metadata filter in `FilterExpressionBuilder` |
| How do you handle long-running indexing? | `@Async` executor, status polling, persisted progress, `FAILED` state |
| Why SSE rather than WebSockets? | One-way server→client token stream; simple over HTTP; custom client because `EventSource` is GET-only |
| How are GitHub tokens protected? | `CryptoConfig` / `TextEncryptor`; decrypted only inside `IndexingService` |
| How do you reduce hallucinations? | System prompt constraint + retrieved context + citations |
| What would you improve? | See below |

## 8. Honest limitations / improvement ideas (useful to mention in interviews)

- No README, tests are only the default `contextLoads`-style test; add unit tests for `CodeFileFilter`, `CodeChunker`, and integration tests with Testcontainers (pgvector).
- Chunking is token-based, not syntax-aware; line ranges in citations are not stored in chunk metadata (the prompt asks for them, but only `filePath`/`chunkIndex` are saved).
- Whole-repo re-index on every run — could use the Git commit SHA / blob SHA to index incrementally, or webhooks to auto-refresh.
- Indexing runs in-process; a job queue would give retries and horizontal scaling.
- CSRF is disabled (session cookie + CORS only) — fine for a prototype, should be revisited.
- Chat history is not fed back into the prompt (each question is answered from fresh retrieval only) *(inferred from `ChatPromptBuilder`, which takes only context + question)*.
- Add hybrid search (BM25 + vector) and re-ranking for better retrieval; rate limiting per user on chat.

> **Resume honesty tip:** only claim what you built or can explain. Read through `IndexingService`, `ChatStreamHandler`, and `stream-chat.ts` before interviews — those three files cover most questions.
