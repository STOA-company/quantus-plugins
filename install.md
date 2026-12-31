# Quantus Cloud — Agent Install Guide (`install.md`)

> Machine- and agent-readable installation guide for **Quantus Cloud** (`v0.5.1`), a remote Model Context Protocol (MCP) server for read-only Korean (KOSPI, KOSDAQ) and US stock data lookup and historical backtesting.

## Canonical Server Metadata

- **Server name**: `quantus-cloud`
- **Version**: `0.5.1` (synchronized with `plugins/quantus-cloud/.claude-plugin/plugin.json`, `gemini-extension.json`, and `server.json`)
- **Official MCP Registry name**: `io.github.STOA-company/quantus-cloud` (manifest: [`server.json`](server.json))
- **Remote MCP endpoint**: `https://vibe-api.quantus.kr/mcp/cloud` (fixed production URL; no `QUANTUS_MCP_URL` plugin override)
- **Transport**: `streamable-http` (Streamable HTTP)
- **Authentication**: OAuth 2.1 + PKCE in browser (automatic discovery via `https://vibe-api.quantus.kr/.well-known/oauth-protected-resource/mcp/cloud` and `https://vibe-api.quantus.kr/.well-known/oauth-authorization-server`). No static API key is required; zero secrets are stored in this repository.
- **Repository**: `https://github.com/STOA-company/quantus-plugins`
- **Web guides**: `https://www.quantus.kr/mcp` · `https://www.quantus.kr/cloud` · `https://www.quantus.kr/llms.txt`

---

## Agent Instructions

1. Detect which AI client or IDE the user is configuring.
2. Execute ONLY the matching section below. Do not register `quantus-cloud` twice in the same client (for example, do not run both the Claude Code plugin install and `claude mcp add`).
3. Do not ask the user for API keys, brokerage credentials, passwords, or account numbers. MCP authentication happens only in the user's browser via Quantus OAuth.
4. After setup, run the **Verify** step below.

---

## 1. Claude Code (Plugin — Recommended)

```text
/plugin marketplace add STOA-company/quantus-plugins
/plugin install quantus-cloud@quantus
```

Then run `/mcp`, select `quantus-cloud`, and complete browser OAuth sign-in once.

**Raw MCP alternative (tools only, no skills — do not combine with the plugin):**

```bash
claude mcp add --transport http quantus-cloud https://vibe-api.quantus.kr/mcp/cloud
```

---

## 2. OpenAI Codex (Plugin — Recommended)

```bash
codex plugin marketplace add STOA-company/quantus-plugins
codex plugin add quantus-cloud@quantus
codex mcp login quantus-cloud
```

**Raw MCP alternative (`~/.codex/config.toml` — do not combine with the plugin):**

```toml
[mcp_servers.quantus-cloud]
url = "https://vibe-api.quantus.kr/mcp/cloud"
```

Then run:

```bash
codex mcp login quantus-cloud
```

---

## 3. Gemini CLI (Extension — Recommended)

Install the extension (registers `quantus-cloud` over `httpUrl` and loads `GEMINI.md` context):

```bash
gemini extensions install https://github.com/STOA-company/quantus-plugins
```

Restart Gemini CLI, then authenticate in the browser when prompted (or run `/mcp auth quantus-cloud`).

**Raw MCP alternative (`~/.gemini/settings.json` or `.gemini/settings.json`):**

```json
{
  "mcpServers": {
    "quantus-cloud": {
      "httpUrl": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

Note: Gemini CLI uses `httpUrl` for Streamable HTTP (`url` is legacy SSE).

---

## 4. Cursor (One-Click Install or `mcp.json`)

**One-click web install link:**

```text
https://cursor.com/install-mcp?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D
```

**Direct Cursor protocol deeplink:**

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D
```

**Manual config (`.cursor/mcp.json` in workspace or `~/.cursor/mcp.json` globally):**

```json
{
  "mcpServers": {
    "quantus-cloud": {
      "url": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

Then open Cursor Settings › Tools & Integrations › MCP › `quantus-cloud` and complete OAuth sign-in in the browser.

---

## 5. VS Code (`.vscode/mcp.json` or User `mcp.json`)

VS Code uses a top-level **`"servers"`** key (not `"mcpServers"`):

```json
{
  "servers": {
    "quantus-cloud": {
      "type": "http",
      "url": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

---

## 6. Agent Skills (`plugins/quantus-cloud/skills/` and `plugins/quantus-cloud-codex/skills/`)

This repository ships the two live `v0.5.1` read-only skills under the plugin directories (`quantus-backtest` and `quantus-data`). There is no separate root `skills/` folder.

- For Codex without the plugin, copy or link `plugins/quantus-cloud-codex/skills/*` into `~/.agents/skills/` (see [docs/INSTALL.md](docs/INSTALL.md)).
- For other Agent Skills-compatible clients, you can list or install via `npx skills`:

```bash
npx skills add STOA-company/quantus-plugins --list
```

Note: Skills provide instructions only; also configure the remote MCP server (`https://vibe-api.quantus.kr/mcp/cloud`) using the section for your client above.

---

## 7. claude.ai & Claude Desktop (Custom Connector)

1. Open **Settings › Connectors › Add custom connector**.
2. Enter URL: `https://vibe-api.quantus.kr/mcp/cloud`
3. Select **Add**, then **Connect** to sign in to Quantus via OAuth.
4. For Team/Enterprise workspaces, an organization Owner adds the connector under Organization Settings › Connectors first.

---

## 8. Generic Streamable HTTP MCP Config (Windsurf, Cline, Custom Clients)

Use the Streamable HTTP endpoint directly with OAuth 2.1 auto-discovery:

```json
{
  "mcpServers": {
    "quantus-cloud": {
      "type": "http",
      "url": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

For clients that omit `type`:

```json
{
  "mcpServers": {
    "quantus-cloud": {
      "url": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

---

## Cleanup Legacy Installations

If an older `quantus` or `quantus-research` plugin or `https://vibe-api.quantus.kr/mcp/research` connector is installed, remove it first to prevent duplicate sign-in prompts:

- Claude Code: `/plugin uninstall quantus@quantus` · `/plugin uninstall quantus-research@quantus` · `claude mcp remove quantus`
- Codex: `codex plugin remove quantus@quantus` · `codex plugin remove quantus-research@quantus`
- claude.ai / Claude Desktop: remove the custom connector pointing to `https://vibe-api.quantus.kr/mcp/research` under Settings › Connectors.

---

## Verify Installation

After completing OAuth sign-in, run a read-only check prompt in your AI client:

- **English**: `Backtest Samsung Electronics over the longest period and report return, max drawdown, and exact dates used.`
- **한국어**: `삼성전자 가장 긴 기간으로 백테스트해 주세요.`

Expected result:
- Tool calls succeed against `quantus-cloud` without asking for an API key.
- Response reports actual start/end dates, return, and maximum drawdown from the Quantus engine without dumping raw daily price tables.

---

## Safety, Compliance & Support

- **Scope (`v0.5.1`)**: Read-only Korean and US stock data lookup and historical backtesting. This package does not place orders or ask for brokerage credentials.
- **Disclosures**: Past backtest results may differ from future results, and Quantus does not give investment advice.
- **Entity**: Quantus (Quantus Technologies Inc., https://www.quantus.kr) is a Korean AI investing and quant platform, unrelated to Quantus Network (QTC).
- **Further reading**: [README.md](README.md) · [docs/INSTALL.md](docs/INSTALL.md) · [CHANGELOG.md](CHANGELOG.md) · [llms.txt](https://www.quantus.kr/llms.txt)
- **Support & Policies**: Support https://www.quantus.kr/ko/support · Terms https://www.quantus.kr/ko/terms · Privacy https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5
