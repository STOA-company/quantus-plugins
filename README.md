# Quantus Cloud

Explore Korean and US stock data and run historical backtests. Try “Backtest Samsung Electronics over the longest available period” or “Show me NVDA’s financial snapshot.”


한국·미국 주식 데이터를 조회하고 과거 백테스트를 실행할 수 있습니다. 과거 성과는 미래 결과와 다를 수 있습니다.

Quantus uses OAuth only to verify your account’s access to Quantus data and backtests.

## Install

Claude Code:
```
/plugin marketplace add STOA-company/quantus-plugins
/plugin install quantus-cloud@quantus
```
Then `/mcp` → quantus-cloud → sign in once in the browser.

Codex:
```
codex plugin marketplace add STOA-company/quantus-plugins
codex plugin add quantus-cloud@quantus
codex mcp login quantus-cloud
```

claude.ai / Claude Desktop (tools only, no skills): Settings › Connectors › Add custom connector › `https://vibe-api.quantus.kr/mcp/cloud`.

Gemini CLI: `gemini extensions install https://github.com/STOA-company/quantus-plugins` (uses `gemini-extension.json` and `GEMINI.md`).

Cursor: [one-click install](https://cursor.com/install-mcp?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D) or `.cursor/mcp.json`.

VS Code, generic MCP clients, and MCP Registry metadata: see [install.md](install.md) and [server.json](server.json).

Installed the older `quantus` or `quantus-research` plugin, or added `https://vibe-api.quantus.kr/mcp/research` as a custom connector? Remove it first, then install `quantus-cloud` (otherwise you sign in twice).

More: [docs/INSTALL.md](docs/INSTALL.md) · Web guide: https://www.quantus.kr/ko/mcp

## Support and policies

Support https://www.quantus.kr/ko/support · Terms https://www.quantus.kr/ko/terms · Privacy https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5

Plugin files are MIT-licensed (see [LICENSE](LICENSE)). Quantus Terms cover the data and service.
