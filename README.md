# Claude Code via GitHub Copilot

Use **Claude Code for free** by routing it through your existing GitHub Copilot subscription.

This project runs a lightweight local proxy that translates between Anthropic's Messages API (which Claude Code speaks) and OpenAI's Chat Completions API (which GitHub Copilot speaks). No Anthropic API key needed — just your Copilot subscription.

## Features

- **Full API Translation** — Anthropic Messages API ↔ OpenAI Chat Completions, including streaming
- **GPT-5 Compatibility** — Automatically routes model requests to the compatible Copilot API endpoint (`/chat/completions` or `/responses`)
- **Web Search** — Emulates Anthropic's `web_search_20250305` tool using DuckDuckGo Lite (free) or Brave Search API
- **Docker Support** — Run the proxy as an always-on container that survives reboots
- **Zero Dependencies** — Pure Node.js, no npm install needed

## Prerequisites

- GitHub account with an **active Copilot subscription** (Individual, Business, or Enterprise)
- [Node.js](https://nodejs.org/) 18+ (or [Docker](https://www.docker.com/))
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed (`npm install -g @anthropic-ai/claude-code`)

## Quick Start

### 1. Authenticate
```bash
cd claude-code-copilot
node scripts/auth.mjs
```

The auth script opens a GitHub device code flow in your browser. Your token is saved to `~/.claude-copilot-auth.json`.

### 2. Start Claude Code

**One-command launcher (recommended):**
```bash
./scripts/launch.sh
```

This auto-starts the proxy (via Docker if available, otherwise as a background process) and launches Claude Code.

### 3. Select your model

Inside Claude Code, use `/model` to switch between available models.

## Supported Models

The proxy currently supports these model IDs:

- `claude-opus-4-6`
- `claude-sonnet-4-5-20250929`
- `claude-sonnet-4-20250514`
- `claude-opus-4-5-20251101`
- `claude-haiku-4-5`
- `gpt-5.5`
- `gpt-5.4`
- `gpt-5.4-mini`
- `gpt-5.3-codex`

Notes:
- `gpt-5.5`, `gpt-5.4-mini`, `gpt-5.3-codex` are routed to Copilot's `/responses` endpoint by default.
- `gpt-5.4` uses `/chat/completions` with `max_completion_tokens`.
- You can override routing with `COPILOT_RESPONSES_MODELS` and `COPILOT_CHAT_MODELS`.

## Web Search

The proxy emulates Anthropic's web search tool so Claude Code's WebSearch works automatically.

**Search providers:**
- **Brave Search API** — Best results. Set `BRAVE_API_KEY` env var (free tier: 2000 queries/month at [api.search.brave.com](https://api.search.brave.com/))
- **DuckDuckGo Lite** — Free, no API key needed (default)

## How It Works

Claude Code sends requests in Anthropic format → proxy translates to OpenAI format → forwarded to GitHub Copilot → responses translated back. No data is stored or logged.

## Troubleshooting

**"401 Unauthorized" from Copilot**
```bash
rm ~/.claude-copilot-auth.json
node scripts/auth.mjs
```

**"EADDRINUSE: address already in use"**
```bash
lsof -ti:18080 | xargs kill -9
```

**Proxy running but Claude Code shows errors**


**"unsupported_api_for_model" / "model is not accessible via /chat/completions"**

This means the model exists but is not available on the endpoint being used.

- By default, this proxy auto-routes GPT-5 models to a compatible endpoint.
- If you manually forced routing via env vars, check them first:

```bash
echo "$COPILOT_RESPONSES_MODELS"
echo "$COPILOT_CHAT_MODELS"
```

- Remove or correct overrides if needed, then restart the proxy.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `COPILOT_PROXY_PORT` | `18080` | Port for the local proxy |
| `COPILOT_AUTH_FILE` | `~/.claude-copilot-auth.json` | Path to saved OAuth token |
| `COPILOT_RESPONSES_MODELS` | *(none)* | Comma-separated model IDs to force through `/responses` (e.g. `gpt-5.5,gpt-5.4-mini`) |
| `COPILOT_CHAT_MODELS` | *(none)* | Comma-separated model IDs to force through `/chat/completions` |
| `BRAVE_API_KEY` | *(none)* | Brave Search API key for web search |
| `WEB_SEARCH_MAX_RESULTS` | `5` | Max search results per query |

## License

MIT
