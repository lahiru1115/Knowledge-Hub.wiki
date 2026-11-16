This page explains how to run Knowledge Hub on your own computer, for trying it out or for working on the code.

There are two ways to run it:

| | **Option A: everything in Docker** | **Option B: services on your machine** |
|---|---|---|
| Best for | Trying the app, working on the web app | Working on the Core API (.NET) or the AI service (Python) |
| You install | Docker | .NET 10 SDK, Node 22+, Python 3.12+ with `uv`, and Docker (for the database) or PostgreSQL with pgvector |
| Start-up | One command | One terminal per service |
| Web app reloads on save | Yes | Yes |
| .NET and Python code reloads on save | No, rebuild the image | Restart the process (or use `dotnet watch`) |

> **Status:** every test suite has been run against a real PostgreSQL and the real API, but the Docker images and the
> full `docker compose up` stack have not been verified yet (see the *Status* section of the README). If a step on this page fails,
> please open an issue with the error output.

**Contents**

1. [What runs where](#what-runs-where)
2. [Option A: everything in Docker](#option-a-everything-in-docker)
3. [Option B: services on your machine](#option-b-services-on-your-machine)
4. [Running the tests](#running-the-tests)
5. [Troubleshooting](#troubleshooting)

---

## What runs where

| Service | What it is | Address on your machine |
|---|---|---|
| `web` | React app (Vite dev server). It forwards `/api` to the Core API | http://localhost:5173 ← **open this one** |
| `core-api` | ASP.NET Core 10 API: accounts, library, search, admin, background jobs | http://localhost:8080 (health check: `/health/live`) |
| `ai-service` | FastAPI: summaries, tag suggestions, semantic search, chat | http://localhost:8000 |
| `postgres` | PostgreSQL 17 with pgvector. One database, `knowledge_hub`, with the schemas `core` and `ai` | `localhost:5432` |
| `ollama` | Runs the local chat model (`llama3.2:3b` by default) | http://localhost:11434 |
| `mailpit` | Catches outgoing email, such as password reset links | http://localhost:8025 (SMTP on port 1025) |
| `jaeger` | Shows request traces across the services | http://localhost:16686 |
| `migrate-core`, `migrate-ai`, `ollama-pull` | One-off jobs: create the tables and download the chat model, then exit | — |

You always use the app through http://localhost:5173. The web app and the API share that address, so the sign-in
cookies work the same way they do in production.

---

## Option A: everything in Docker

### You need

- **Docker Desktop** (Windows or macOS) or **Docker Engine with Compose v2** (Linux). On Windows, use the WSL 2 backend.
- **Git.**
- About **8 GB of RAM** free for Docker and **6 GB of disk space**. The chat model alone is about 2 GB to download and
  2–3 GB of memory to run. To skip it, see [Run without the chat model](#run-without-the-chat-model).
- These ports free: **5173, 8080, 8000, 5432, 11434, 8025, 1025, 16686, 4317.** If you already run PostgreSQL on your
  machine, port 5432 is taken. See [Port 5432 is already in use](#port-5432-is-already-in-use).

### Steps

**1. Get the code**

```bash
git clone https://github.com/lahiru1115/Knowledge-Hub.git
cd Knowledge-Hub
```

**2. (Optional) Create a `.env` file**

Every setting has a development default, so you can skip this step. Create one only if you want to change something,
such as the admin email or the AI profile.

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

```bash
# macOS / Linux / Git Bash
cp .env.example .env
```

Docker Compose reads only some of the values in `.env`:

| Setting | What it does under Docker | Default |
|---|---|---|
| `ADMIN_EMAIL` | The account registered with this email becomes the administrator | `admin@example.com` |
| `AI_PROFILE` | `free` (local models, no cost) or `claude` (paid APIs, see below) | `free` |
| `AI_ENABLED` | Set to `false` to run without the AI service | `true` |
| `LLM_MODEL` | The Ollama chat model to download and use | `llama3.2:3b` |
| `Auth__SigningKey`, `SERVICE_JWT_SECRET` | Signing secrets (development values are built in) | built in |
| `ANTHROPIC_API_KEY`, `VOYAGE_API_KEY`, `PRICE_TABLE` | Claude profile only | empty |

The other lines in `.env.example`, such as `ConnectionStrings__Core=…localhost…` and `AiService__Enabled=false`, are
for [Option B](#option-b-services-on-your-machine). Docker ignores them, so you do not need to change them.

**3. Start Docker**

Open Docker Desktop and wait until it says it is running. On Linux, make sure the Docker service is started.

**4. Start the stack**

```bash
docker compose up
```

The first start takes several minutes. It:

1. builds the Core API and AI service images,
2. starts PostgreSQL and creates the schemas and database roles (`infra/db/init.sql`),
3. runs the database migrations (`migrate-core`, `migrate-ai`),
4. installs the web app's packages inside its container,
5. downloads the chat model (about 2 GB, `ollama-pull`).

The app is ready when the `web` service prints a `Local:` line with http://localhost:5173/. Chat starts working once the
model download finishes. Everything else works before that.

To run it in the background instead, use `docker compose up -d`, and follow the logs with `docker compose logs -f`.

**5. Open the app**

Go to **http://localhost:5173** and register an account.

- **To get an admin account**, register with `admin@example.com`, or with the `ADMIN_EMAIL` you set in `.env`. The
  role is set when the account is created, so set `ADMIN_EMAIL` **before** you register that account. If you are too
  late, see [I registered but I'm not an admin](#i-registered-but-im-not-an-admin).
- **Password reset emails** do not leave your machine: open Mailpit at http://localhost:8025 to read them.
- **Traces** of each request, including background jobs and AI calls, are in Jaeger at http://localhost:16686.

### Run without the chat model

To save the 2 GB download and the memory, start the stack without Ollama:

```bash
docker compose up --scale ollama=0 --scale ollama-pull=0
```

The library, keyword search, summaries and tag suggestions still work (in the free profile, summaries and tags do not
use the chat model). Ask shows that it is unavailable. Semantic search still works, because it uses a small embedding
model that the AI service downloads by itself the first time it is needed.

To turn the AI service off completely, set `AI_ENABLED=false` in `.env`. The app shows the AI features as unavailable
and everything else works.

### Use the Claude profile (paid)

The `claude` profile uses Anthropic's API for summaries, tags and chat, and Voyage AI for embeddings. **It costs
money.** It has a daily cost limit per user and a monthly limit for the whole deployment. In `.env`, set:

```dotenv
AI_PROFILE=claude
ANTHROPIC_API_KEY=your-anthropic-key
VOYAGE_API_KEY=your-voyage-key
PRICE_TABLE={"claude-haiku-5-5": {"input": 0, "output": 0}, "claude-sonnet-5-5": {"input": 0, "output": 0}, "voyage-4-lite": {"input": 0}}
```

Replace the `0`s in `PRICE_TABLE` with each model's price in US dollars per million tokens, from the providers' pricing
pages. The AI service refuses to start without both keys and a price for every model in use. The optional limits
(`DAILY_COST_CAP_USD`, `MONTHLY_COST_CAP_USD`) and model names are listed at the end of `.env.example`.

You can then also skip the local chat model with `--scale ollama=0 --scale ollama-pull=0`.

### Everyday commands

| Task | Command |
|---|---|
| Start in the background | `docker compose up -d` |
| See what is running | `docker compose ps` |
| Follow one service's logs | `docker compose logs -f core-api` |
| Pick up changes to the .NET or Python code | `docker compose up -d --build` |
| Stop everything (keeps your data) | `docker compose down` |
| Start again from an empty database | `docker compose down -v` (see the warning below) |

- **Web app changes** in `apps/web/src` reload in the browser straight away. The container runs the dev server on
  your files.
- **Core API and AI service changes** are built into images, so run `docker compose up -d --build`. This also rebuilds
  the migration jobs, so new migrations are applied.

> **Warning:** `docker compose down -v` deletes the Docker volumes: your database (all accounts and saved resources),
> the downloaded models and the web app's installed packages. The next start downloads the models again.

---

## Option B: services on your machine

Use this when you work on the .NET or Python code and want fast restarts and a debugger. The simplest set-up keeps
PostgreSQL and Mailpit in Docker and runs the three services on your machine.

### You need

| Tool | Version | Check with |
|---|---|---|
| .NET SDK | 10.0.100 or later | `dotnet --version` |
| Node.js | 22 or later | `node --version` |
| Python | 3.12 or later | `python --version` |
| uv (Python package manager) | any recent | `uv --version`. Install: https://docs.astral.sh/uv/getting-started/installation/ |
| Docker | for PostgreSQL and Mailpit | `docker --version` |
| Ollama (optional) | for chat | `ollama --version` |

### Step 1: Database and email

**Recommended: run them in Docker.** This creates the database, the roles and the schemas, and runs both migrations:

```bash
docker compose up -d postgres migrate-core migrate-ai mailpit
```

Wait until `docker compose ps -a` shows `migrate-core` and `migrate-ai` as `Exited (0)`. If port 5432 is already in
use, see [Port 5432 is already in use](#port-5432-is-already-in-use).

<details>
<summary><b>Alternative: your own PostgreSQL</b> (click to expand)</summary>

You need PostgreSQL 16 or later **with the pgvector extension installed**. pgvector is not included in the standard
Windows installer for PostgreSQL. You have to build it yourself, which is why Docker is the recommended route on
Windows.

1. Create the database and apply the set-up script as a superuser:

   ```bash
   createdb -U postgres knowledge_hub
   psql -U postgres -d knowledge_hub -f infra/db/init.sql
   ```

   The script creates four roles with development passwords: `core_migrator`, `core_app`, `ai_migrator` and `ai_app`.

2. Create the Core API tables. This needs the EF Core tool, installed once with
   `dotnet tool install --global dotnet-ef`:

   ```bash
   cd services/core-api
   dotnet ef database update --project src/KnowledgeHub.Infrastructure \
     --connection "Host=localhost;Database=knowledge_hub;Username=core_migrator;Password=core_migrator_dev"
   ```

3. Create the AI service tables:

   ```bash
   cd services/ai-service
   AI_MIGRATOR_DATABASE_URL=postgresql://ai_migrator:ai_migrator_dev@localhost:5432/knowledge_hub uv run alembic upgrade head
   ```

   In PowerShell, set the variable first: `$env:AI_MIGRATOR_DATABASE_URL = "postgresql://…"`, then run
   `uv run alembic upgrade head`.

4. For password reset emails, run any SMTP server on `localhost:1025`. Mailpit is the easiest:
   `docker compose up -d mailpit`.

</details>

### Step 2: Core API

From `services/core-api`, set the settings and start it.

**PowerShell**

```powershell
cd services/core-api
$env:ConnectionStrings__Core = "Host=localhost;Database=knowledge_hub;Username=core_app;Password=core_app_dev"
$env:Auth__SigningKey = "a-local-signing-key-of-at-least-32-bytes"
$env:Auth__SecureCookies = "false"
$env:Auth__AdminEmail = "admin@example.com"
$env:ASPNETCORE_URLS = "http://localhost:8080"
dotnet run --project src/KnowledgeHub.Api
```

**Bash**

```bash
cd services/core-api
export ConnectionStrings__Core="Host=localhost;Database=knowledge_hub;Username=core_app;Password=core_app_dev"
export Auth__SigningKey="a-local-signing-key-of-at-least-32-bytes"
export Auth__SecureCookies=false
export Auth__AdminEmail=admin@example.com
export ASPNETCORE_URLS=http://localhost:8080
dotnet run --project src/KnowledgeHub.Api
```

Check that it is up: http://localhost:8080/health/live should answer `live`.

- `Auth__SecureCookies=false` is needed because you are on `http://`. Without it, the browser drops the sign-in
  cookies and you cannot stay signed in.
- Without the AI service (the default), the app works and shows the AI features as unavailable. Background jobs
  finish without calling the AI service.
- For hot reload, use `dotnet watch --project src/KnowledgeHub.Api` instead of `dotnet run`.

### Step 3: AI service (optional)

Summaries and tag suggestions need no model. Semantic search downloads a small embedding model on first use. Chat
needs Ollama with a model: install Ollama, then run `ollama pull llama3.2:3b`.

**PowerShell**

```powershell
cd services/ai-service
$env:AI_DATABASE_URL = "postgresql://ai_app:ai_app_dev@localhost:5432/knowledge_hub"
$env:SERVICE_JWT_SECRET = "a-local-service-secret-of-at-least-32-bytes"
uv run uvicorn app.main:create_app --factory --port 8000
```

**Bash**

```bash
cd services/ai-service
export AI_DATABASE_URL=postgresql://ai_app:ai_app_dev@localhost:5432/knowledge_hub
export SERVICE_JWT_SECRET=a-local-service-secret-of-at-least-32-bytes
uv run uvicorn app.main:create_app --factory --port 8000
```

The first `uv run` creates a virtual environment and installs the dependencies. Then **restart the Core API** with two
more settings, so it calls the AI service:

```powershell
$env:AiService__Enabled = "true"
$env:AiService__JwtSecret = "a-local-service-secret-of-at-least-32-bytes"   # must equal SERVICE_JWT_SECRET
```

(In Bash: `export AiService__Enabled=true AiService__JwtSecret=…`.) The AI service address defaults to
`http://localhost:8000`.

### Step 4: Web app

```bash
cd apps/web
npm ci
npm run dev
```

Open **http://localhost:5173**. The dev server forwards `/api` to `http://localhost:8080`. To point it somewhere else,
set `VITE_API_TARGET`.

---

## Running the tests

| Part | Command | Needs |
|---|---|---|
| Web (unit) | `npm test` in `apps/web` | Nothing |
| Core API | `dotnet test` in `services/core-api` | Docker (Testcontainers starts PostgreSQL), or set `KH_TEST_MIGRATOR_CONNECTION` and `KH_TEST_APP_CONNECTION` |
| AI service | `uv run pytest` in `services/ai-service` | PostgreSQL with the `ai` schema migrated (`AI_TEST_APP_URL`, `AI_TEST_MIGRATOR_URL`) |
| Browser (end to end) | `npm run e2e` in `apps/web` | A running stack. See `apps/web/e2e/README.md`: it needs raised rate limits and its own mail server on ports 1025 and 8025, so stop Mailpit first |
| API contract | `contracts/run-schemathesis.sh` | A running Core API with raised rate limits |

---

## Troubleshooting

### `failed to connect to the docker API … dockerDesktopLinuxEngine`

Docker Desktop is not running. Start it, wait until it says it is running, and try again.

### Port 5432 is already in use

You see `Bind for 0.0.0.0:5432 failed: port is already allocated` (or a similar error) because PostgreSQL is already
installed and running on your machine. There are two fixes.

**Stop your local PostgreSQL** while you use Knowledge Hub. In PowerShell **as administrator**:

```powershell
Get-Service *postgres*                  # find the name, for example postgresql-x64-18
Stop-Service postgresql-x64-18
```

Start it again later with `Start-Service`. On macOS with Homebrew: `brew services stop postgresql`. On Linux:
`sudo systemctl stop postgresql`.

**Or move the Docker database to another port.** Create a file called `compose.override.yaml` next to `compose.yaml`.
Docker Compose picks it up automatically:

```yaml
services:
  postgres:
    ports: !override
      - "5433:5432"
```

The services inside Docker still reach the database as before. Only connections from your machine change: in Option B,
use `localhost:5433` (`Port=5433` in the Core API connection string, `@localhost:5433` in the AI service URLs). The
same approach works for any other port that is taken. `!override` needs Docker Compose 2.24 or later.

`compose.override.yaml` is personal, so keep it out of commits. Add it to `.git/info/exclude`.

### I can sign in, but I am signed out straight away

The sign-in cookies are marked `Secure`, and the browser drops them on `http://`. Under Docker this is already handled.
In Option B, start the Core API with `Auth__SecureCookies=false`.

### Chat says it is unavailable

- **Docker:** the chat model may still be downloading. Check with `docker compose logs -f ollama-pull`. Once it
  finishes, chat works without a restart.
- **Option B:** check that Ollama is running (`ollama list` should show `llama3.2:3b`), the AI service is running, and
  the Core API was started with `AiService__Enabled=true` and the same secret as the AI service.

### All AI features say they are unavailable

The Core API cannot reach the AI service, or the two secrets do not match. Under Docker, check
`docker compose logs ai-service`. In Option B, `AiService__JwtSecret` (Core API) must equal `SERVICE_JWT_SECRET`
(AI service), and both must be at least 32 characters.

### The first semantic search is slow

The AI service downloads its small embedding model the first time it needs it. Under Docker it is kept in the
`models` volume, so this happens only once.

### I registered but I'm not an admin

The admin role is given when an account is **created** with the `ADMIN_EMAIL` address. If you registered first, make
the account an admin in the database:

```bash
docker compose exec postgres psql -U postgres -d knowledge_hub \
  -c "UPDATE core.users SET role = 'admin' WHERE email = 'you@example.com';"
```

Then sign out and sign in again.

### Database errors after changing `infra/db/init.sql`

The set-up script runs only the first time the database volume is created. To run it again, start from an empty
database with `docker compose down -v`. This deletes all local data; see the warning in
[Everyday commands](#everyday-commands).

### The `web` container takes long to start

The first start runs `npm ci` inside the container. The packages are kept in a Docker volume, so later starts are
quick. If packages get into a bad state, remove that volume: `docker compose down`, then
`docker volume rm knowledge-hub_web-node-modules`.
