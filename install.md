# Quantus Cloud — Agent Install Guide (`install.md`)

> Machine- and agent-readable installation guide for **Quantus Cloud**, a remote Model Context Protocol (MCP) server for Korean stock market (KOSPI, KOSDAQ) and US stock backtesting, financials and PER/PBR factor screening, and human-confirmed order cards.

## Canonical Server Metadata

- **Server name**: `quantus-cloud`
- **Official MCP Registry name**: `io.github.STOA-company/quantus-cloud` (manifest: [`server.json`](server.json))
- **Remote MCP endpoint**: `https://vibe-api.quantus.kr/mcp/cloud`
- **Transport**: `streamable-http` (Streamable HTTP)
- **Authentication**: OAuth 2.1 + PKCE in browser (automatic discovery via `https://vibe-api.quantus.kr/.well-known/oauth-protected-resource/mcp/cloud` and `https://vibe-api.quantus.kr/.well-known/oauth-authorization-server`). No static API key is required for MCP; zero secrets are stored in this repository.
- **Repository**: `https://github.com/STOA-company/quantus-plugins`
- **Web guides**: `https://www.quantus.kr/mcp` · `https://www.quantus.kr/cloud` · `https://www.quantus.kr/llms.txt`

---

## Agent Instructions

1. Detect which AI client or IDE the user is configuring.
2. Execute ONLY the matching section below. Do not register `quantus-cloud` twice in the same client (for example, do not run both the Claude Code plugin install and `claude mcp add`).
3. Do not ask the user for API keys, brokerage credentials, or account numbers. MCP authentication happens only in the user's browser via Quantus OAuth.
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

Install the extension (registers `quantus-cloud` over `httpUrl`, `GEMINI.md` context, and agent skills under `skills/`):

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

## 5. `npx skills` (Cross-Agent Skills)

Install the three Quantus Cloud skills (`quantus-backtest`, `quantus-data`, `quantus-order`) into Claude Code, Codex, Cursor, Gemini CLI, OpenCode, or any Agent Skills-compatible client:

```bash
npx skills add STOA-company/quantus-plugins
```

To inspect available skills before installing:

```bash
npx skills add STOA-company/quantus-plugins --list
```

Note: `npx skills` installs skill instructions only; also configure the remote MCP server (`https://vibe-api.quantus.kr/mcp/cloud`) using the section for your client above.

---

## 6. claude.ai & Claude Desktop (Custom Connector)

1. Open **Settings › Connectors › Add custom connector**.
2. Enter URL: `https://vibe-api.quantus.kr/mcp/cloud`
3. Select **Add**, then **Connect** to sign in to Quantus via OAuth.
4. For Team/Enterprise workspaces, an organization Owner adds the connector under Organization Settings › Connectors first.

---

## 7. ChatGPT

1. Open **Settings › Apps & Connectors** (or Connectors in ChatGPT) and connect **Quantus Cloud** via the official directory listing (once published) or add a custom MCP connector with URL `https://vibe-api.quantus.kr/mcp/cloud`.
2. Sign in to Quantus once via OAuth in the browser.

---

## 8. Generic Streamable HTTP MCP Config (Windsurf, Cline, VS Code, Custom Clients)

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

For clients that use `streamable-http` or omit `type`:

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

---

## Verify Installation

After completing OAuth sign-in, run a read-only check prompt in your AI client:

- **English**: `Backtest Samsung Electronics over the longest period and report return, max drawdown, and exact dates used.`
- **한국어**: `삼성전자 가장 긴 기간으로 백테스트해 줘`

Expected result:
- Tool calls succeed against `quantus-cloud` without asking for an API key.
- Response reports actual start/end dates, return, and maximum drawdown from the Quantus engine.
- Asking to buy a stock returns a Quantus confirm-card link only; no order is placed from chat.

---

## Safety, Compliance & Support

- **Orders**: Orders go out only after you press confirm on the Quantus screen; they are then placed in your own brokerage account (Korea Investment & Securities or DB Securities) through the official brokerage API you connected in Quantus.
- **Cloud instances**: Cloud instance rental tools (rent an instance to upload and run your own code: upload, start, logs, status, stop) appear once Quantus Cloud opens to customers.
- **Disclosures**: Past backtest results do not guarantee future returns, and Quantus does not give investment advice.
- **Entity**: Quantus (Quantus Technologies Inc., https://www.quantus.kr) is a Korean AI investing & quant platform — unrelated to Quantus Network (QTC).
- **Further reading**: [README.md](README.md) · [docs/INSTALL.md](docs/INSTALL.md) · [CHANGELOG.md](CHANGELOG.md) · [llms.txt](https://www.quantus.kr/llms.txt)
- **Support & Policies**: Support https://www.quantus.kr/ko/support · Terms https://www.quantus.kr/ko/terms · Privacy https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5
