# Open WebUI + Groq — setup in a new folder

ChatGPT-style UI in the browser, using **Groq** as the model provider (same API as a Python `chat.py` script).

| Resource | Link |
|----------|------|
| Open WebUI | https://github.com/open-webui/open-webui |
| Quick start | https://docs.openwebui.com/getting-started/quick-start/ |
| Groq (OpenAI-compatible) | https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-openai-compatible/ |
| Groq API docs | https://console.groq.com/docs/openai |

---

## What you need

| Requirement | Notes |
|-------------|--------|
| **Docker Desktop** (Mac) | https://docs.docker.com/get-docker/ |
| **Groq API key** | https://console.groq.com/keys |
| **Disk** | Use `:slim` image if you only chat via Groq (~200 MB vs ~1.6 GB for `:main`) |

Open WebUI does **not** ship models. It connects to providers (here: Groq).

---

## Folder layout (recommended)

Create a dedicated folder anywhere on your machine:

```text
web-ai/
├── docker-compose.yml
├── .env                    # optional: WEBUI_SECRET_KEY only — do not commit
└── README.txt
```

A `.gitignore` in this repo already excludes `.env` and other local artifacts.

---

## Step 1 — Generate a persistent secret key

Without a fixed `WEBUI_SECRET_KEY`, recreating the container logs everyone out.

```bash
openssl rand -hex 32
```

Use the output as `WEBUI_SECRET_KEY` in `docker-compose.yml`.

---

## Step 2 — `docker-compose.yml`

**Standard image** (heavier; includes local embeddings/Whisper stack):

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    volumes:
      - open-webui:/app/backend/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      - WEBUI_SECRET_KEY=REPLACE_WITH_openssl_rand_hex_32
    restart: unless-stopped

volumes:
  open-webui:
```

**Groq-only (lighter)** — use this image instead:

```yaml
    image: ghcr.io/open-webui/open-webui:slim
```

Slim is appropriate when you only chat through Groq (no local RAG/Whisper inside the container).

**Port mapping:** Use `HOST:8080` (e.g. `3000:8080`). The app listens on **8080 inside** the container — not `3000:3000`.

---

## Step 3 — Start Open WebUI

```bash
cd /path/to/web-ai
docker compose up -d
```

First start may take about a minute:

```bash
docker compose logs -f
```

Wait for **Uvicorn running on http://0.0.0.0:8080** (or application startup complete).

Open **http://localhost:3000**

---

## Step 4 — Create admin account (once)

1. **Create Admin Account** on the first screen.
2. The first user is **admin** (users, connections, instance settings).
3. Public sign-up usually disables after admin exists.
4. Keep the admin password safe.

**Optional — local solo use, no login** (irreversible; do not use if you need multiple accounts later):

```yaml
      - WEBUI_AUTH=False
```

Add under `environment:` in `docker-compose.yml`, then:

```bash
docker compose up -d --force-recreate
```

---

## Step 5 — Connect Groq (admin)

1. **Avatar** (bottom left) → **Admin Panel** → **Settings** → **Connections**.
2. Click **+** under OpenAI API connections.
3. Choose **OpenAI-Compatible (Chat Completions)**.
4. Configure:

| Field | Value |
|--------|--------|
| **URL** | `https://api.groq.com/openai/v1` |
| **API Key** | Your key from console.groq.com |
| **Model IDs** | Usually leave empty — Groq supports `/models` auto-detection |

5. **Save**. Optionally **Verify Connection**.
6. If models are missing, add **Model IDs** manually, e.g. `openai/gpt-oss-20b`, `openai/gpt-oss-120b`.

**Model note:** Groq retired older Llama chat model IDs; prefer **gpt-oss** / **compound** models per current Groq docs.

Prefer entering the Groq key in the UI rather than in `docker-compose.yml` if the folder might be shared or committed.

---

## Step 6 — Chat

1. **New Chat**
2. Select a Groq model (e.g. `openai/gpt-oss-20b`)
3. Send a message

Chats and settings persist in the Docker volume `open-webui`.

---

## Daily commands

```bash
docker compose down          # stop
docker compose up -d         # start
docker compose pull          # update image
docker compose up -d         # recreate with new image
docker compose logs -f       # logs
```

---

## Uninstall

```bash
# Stop; keep data in volume
docker compose down

# Stop and delete all chats/settings
docker compose down -v

# Remove image (optional)
docker rmi ghcr.io/open-webui/open-webui:main
# or ghcr.io/open-webui/open-webui:slim
```

---

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| Page won’t load | Confirm `3000:8080`, `docker compose ps`, check logs |
| No models | Re-check URL and API key; add Model IDs manually |
| 401 errors | Regenerate key at Groq console |
| Rate limits | Groq free-tier caps (same as scripting) |
| Port 3000 busy | Use `3001:8080` and open http://localhost:3001 |

---

## Alternative: Python install (no Docker)

Requires **Python 3.11 or 3.12** (not 3.13). See official docs for `ffmpeg` if you use speech features.

```bash
cd web-ai
python3.12 -m venv .venv
source .venv/bin/activate
pip install open-webui
DATA_DIR=./data WEBUI_SECRET_KEY=your_hex_key open-webui serve --port 3000
```

Default URL without `--port`: http://localhost:8080

A pip install does **not** load a `.env` from your cwd the same way as a small Python script — export `WEBUI_SECRET_KEY` and `DATA_DIR` in the shell.

Connect Groq the same way: **Settings → Connections**.

---

## Alternative: build from source

Only if you plan to develop Open WebUI itself: clone https://github.com/open-webui/open-webui and follow **Developing Open WebUI** in their docs.

For using Groq in a chat UI, Docker Compose above is the usual path.

---

## vs a Python `chat.py` test script

| | `chat.py` | Open WebUI |
|--|-----------|------------|
| Interface | Terminal / JSON | Browser, threads, history |
| Backend | Groq SDK | Same Groq HTTP API |
| Secrets | Project `.env` | Admin → Connections (stored in volume DB) |

---

## Name confusion

| Project | Purpose |
|---------|---------|
| **open-webui/open-webui** | Self-hosted ChatGPT-style **chat** (this guide) |
| **thesysdev/openui** | **Generative UI** framework (model-built forms/charts — different product) |