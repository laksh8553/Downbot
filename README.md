# Downbot

A full-stack, multi-model AI chat application with persistent cross-session user memory, real-time web search via MCP, Server-Sent Events (SSE) token streaming, and rotating JWT authentication.

## Features

### AI & Conversation Engine
- **Tool-Calling AI Agent**: Powered by LangChain (`createAgent`), combining a Cohere `command-a-plus-05-2026` chat model (via Cohere's OpenAI-compatible API) with custom tools and external MCP tools.
- **Real-Time Token Streaming (SSE)**: Streams assistant responses incrementally over `text/event-stream` (`ReadableStream` on the client), emitting conversation metadata first (`conversationId`, `title`) followed by `AIMessageChunk` content chunks.
- **Persistent Long-Term User Memory**: Custom LangChain tools (`getUserContext` and `setUserContext`) allow the AI agent to store and recall user-specific context across sessions in MongoDB (`Context` model).
- **MCP Web Search Integration**: Connects to a Tavily MCP server via `@langchain/mcp-adapters` (`MCPAdapter`) so the agent can dynamically invoke external search tools.
- **Automatic Conversation Title Generation**: Uses Groq (`qwen/qwen3.8-27b` via `@langchain/groq`) with Zod structured outputs (`withStructuredOutput`) to generate concise, relevant titles (≤ 60 chars) for new chats from the user's first prompt.
- **LLM & Agent Observability (LangSmith)**: Instrumented via LangSmith environment tracing (`LANGSMITH_TRACING`) to inspect multi-step agent runs, Cohere/Groq model latency, token usage, memory tool calls, and Tavily MCP executions.
- **Conversation & Message Persistence**: Stores user conversations and chronological message history (`user`, `assistant`, `tool`) in MongoDB with indexed queries and strict per-user ownership checks.

### Frontend Chat Experience
- **Four-Layer Feature Architecture**: Organized into `API/`, `State/`, `Hooks/`, and `UI/` layers for both `auth` and `conversation` features.
- **Optimized Streaming UI**: Isolates in-flight tokens in `aiLatestMessage` so only `StreamingMessage` re-renders per token while committed messages stay memoized.
- **Smart Auto-Scroll & Stream Cancellation**: Follows incoming tokens only when the reader is near the bottom (`160px` threshold) and aborts active streams via `AbortController` on sign-out or unmount.
- **Rich Markdown Rendering**: Renders GitHub-flavored Markdown (`react-markdown` + `remark-gfm`) with scrollable tables, external link handling, and no raw HTML injection.
- **Responsive & Accessible UI**: Collapsible mobile conversation drawer, auto-resizing composer (`Enter` to send, `Shift+Enter` for newline, IME composition guard), keyboard/screen-reader landmarks, and automatic light/dark theming via Tailwind CSS v4 (`prefers-color-scheme`).

### Authentication & Security
- **Dual-Token JWT Session Architecture**: Short-lived 15-minute access tokens stored only in Redux memory (never `localStorage`/`sessionStorage`) paired with 7-day HTTP-only `SameSite=Strict` refresh cookies scoped to `/api/v1/auth`.
- **Atomic Refresh Token Rotation**: Enforces one active session per user with unique `jti` claims and atomic compare-and-swap rotation in MongoDB to prevent token replay.
- **Single-Flight Token Refresh**: Deduplicates concurrent `401` refresh calls across Axios and `fetch` SSE requests, automatically retrying the original request once refreshed.
- **Hardened Credentials & API Guardrails**: `bcryptjs` (10 rounds, 72-byte UTF-8 password guard), timing-equalized login checks, `express-validator` input validation, `express-rate-limit` (30 failed attempts per IP / 15 min), `16kb` payload limits, and `Cache-Control: no-store` on auth routes.

## Tech Stack

- **Frontend**: React 19, Vite 7, Redux Toolkit, React Router 7, Tailwind CSS v4, Axios, `react-markdown`, `remark-gfm`, `lucide-react`, `@fontsource/inter`, `@fontsource/plus-jakarta-sans`
- **Backend**: Node.js (`>=22.12.0`, ESM), Express 5, MongoDB & Mongoose 8, `jsonwebtoken`, `bcryptjs`, `express-validator`, `express-rate-limit`, `cookie-parser`, `morgan`
- **AI & Orchestration**: LangChain (`langchain`, `@langchain/core`, `@langchain/openai`, `@langchain/groq`, `@langchain/mcp-adapters`), LangSmith (observability & tracing), Cohere (`command-a-plus-05-2026`), Groq (`qwen/qwen3.8-27b`), Tavily MCP, Zod
- **Testing & Tooling**: Node.js test runner (`node --test`), `supertest`, `mongodb-memory-server`, Vitest, React Testing Library, `axios-mock-adapter`, ESLint 9

## Architecture

```text
backend/src/
  config/       env validation and MongoDB connection lifecycle
  routes/       /api/v1/auth and /api/v1/conversation route definitions
  controller/   auth session lifecycle & SSE AI conversation orchestration
  services/ai/  Cohere chat model, Groq title generator, and memory tools
  DAO/          Mongoose data access layer (user, conversation, message, context)
  models/       Mongoose schemas & indexes
  validators/   express-validator request rules
  middleware/   JWT auth guard, validation error formatting, 404 & central error handler
  utils/        JWT signing/verification, AppError, asyncHandler, API response envelope

frontend/src/
  app/          React Router configuration, Redux store, 404 page
  features/
    auth/       API/ (Axios + refresh interceptor), State/, Hooks/, UI/
    conversation/
      API/      Fetch client with 401 refresh/retry and SSE stream parser
      State/    Redux slice (conversations, message cache, isolated streaming state)
      Hooks/    Request deduplication, stream lifecycle, lazy message loading
      UI/       ChatPage, ConversationSidebar, MessageThread, Composer, MarkdownMessage
```

## API Endpoints

Base path: `/api/v1`

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register user, set refresh cookie, return access JWT |
| `POST` | `/auth/login` | Public | Authenticate user, rotate session cookie, return access JWT |
| `POST` | `/auth/refresh` | Cookie | Atomically rotate refresh token and issue new access JWT |
| `POST` | `/auth/logout` | Cookie | Revoke stored refresh token and clear cookie |
| `GET` | `/auth/me` | Bearer | Return authenticated user profile |
| `POST` | `/conversation` | Bearer | Send message (optional `conversation` ID) and stream AI reply via SSE |
| `GET` | `/conversation` | Bearer | List all conversations owned by the authenticated user |
| `GET` | `/conversation/messages/:conversationId` | Bearer | Fetch chronological messages for an owned conversation |

## Run Locally

Requirements: **Node.js 22.12+**, **MongoDB**, and API keys for **Groq**, **Cohere**, and **Tavily MCP**.

1. Install dependencies from the repository root:
   ```sh
   npm install
   ```

2. Create `backend/.env` from `backend/.env.example`:
   ```sh
   cp backend/.env.example backend/.env
   ```

3. Generate two distinct 32+ character secrets for `ACCESS_TOKEN_SECRET` and `REFRESH_TOKEN_SECRET`:
   ```sh
   node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
   ```

4. Configure `backend/.env`:
   ```env
   NODE_ENV=development
   PORT=3000
   MONGODB_URI=mongodb://127.0.0.1:27017/downbot
   ACCESS_TOKEN_SECRET=<secret-1>
   REFRESH_TOKEN_SECRET=<secret-2>
   GROQ_API_KEY=<your-groq-api-key>
   COHERE_API_KEY=<your-cohere-api-key>
   TAVILY_URL=<your-tavily-mcp-server-url>

   # Optional: LangSmith observability
   # LANGSMITH_TRACING=true
   # LANGSMITH_ENDPOINT=https://api.smith.langchain.com
   # LANGSMITH_API_KEY=<your-langsmith-api-key>
   # LANGSMITH_AGENT_ID=<your-agent-id>
   # LANGSMITH_AGENT_ENVIRONMENT=development
   ```

5. Start both the API and web dev servers:
   ```sh
   npm run dev
   ```
   Open **http://127.0.0.1:5173**. The API listens on port **3000**, and Vite proxies `/api` requests to `http://127.0.0.1:3000` (see [frontend/vite.config.js](./frontend/vite.config.js)). Keep the same hostname (`127.0.0.1` vs `localhost`) while testing so cookies match the origin.

## Validation & Testing

```sh
npm run lint   # Run ESLint across workspaces
npm test       # Run backend (node --test + mongodb-memory-server) and frontend (Vitest) tests
npm run build  # Build production frontend bundle to frontend/dist
```

## Production

1. Build the frontend with `npm run build` (`frontend/dist`).
2. Serve behind a same-origin HTTPS reverse proxy that forwards `/api/*` (without stripping `/api`) to the Express backend and falls back to `index.html` for client routes.
3. Set `NODE_ENV=production` and start the backend with `npm start`.

See [backend API documentation](./backend/README.md) for auth request/response examples.
