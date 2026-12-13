# Changelog

All notable changes to **Quantus Cloud** (`STOA-company/quantus-plugins`) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

> Canonical remote MCP server endpoint: `https://vibe-api.quantus.kr/mcp/cloud` (Streamable HTTP + OAuth 2.1).
> Past backtest results do not guarantee future returns, and Quantus does not give investment advice.

## [Unreleased]

### Added
- **Gemini CLI extension** (`gemini-extension.json`, `GEMINI.md`): installable via `gemini extensions install https://github.com/STOA-company/quantus-plugins`, connecting to `https://vibe-api.quantus.kr/mcp/cloud` via Streamable HTTP (`httpUrl`) with automatic OAuth discovery.
- **Cursor one-click install**: official Cursor web install link (`https://cursor.com/install-mcp`), direct `cursor://anysphere.cursor-deeplink/mcp/install` URI, and workspace config `.cursor/mcp.json`.
- **Cross-agent `npx skills` compatibility**: root `skills/` (`quantus-backtest`, `quantus-data`, `quantus-order`) usable via `npx skills add STOA-company/quantus-plugins` and Gemini CLI extension skill loading, without modifying `plugins/quantus-cloud/`.
- **Agent-friendly `install.md`**: machine- and agent-readable install guide at repository root covering Claude Code, OpenAI Codex, Gemini CLI, Cursor, `npx skills`, claude.ai, Claude Desktop, ChatGPT, and raw Streamable HTTP MCP clients.
- **Official MCP Registry manifest** (`server.json`): validated against `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json` (`io.github.STOA-company/quantus-cloud`, Streamable HTTP remote `https://vibe-api.quantus.kr/mcp/cloud`).
- **Root `CHANGELOG.md`**: canonical patchlog source for external MCP directories and GitHub Releases.

### Changed
- Expanded root `README.md` and `docs/INSTALL.md` with bilingual (English and Korean) setup instructions across Claude Code, OpenAI Codex, Gemini CLI, Cursor, `npx skills`, `install.md`, Official MCP Registry, claude.ai, Claude Desktop, ChatGPT, and generic MCP clients.

## [0.4.2] - 2026-11-26

### Changed
- Clarified brokerage API wording across `quantus-cloud` metadata and docs to specify Korea Investment & Securities and DB Securities official brokerage APIs connected by the customer in Quantus (`030c2b7`, PR #12).

## [0.4.1] - 2026-11-26

### Changed
- Standardized cloud instance rental wording ("rent an instance to upload and run your own code — appear once Quantus Cloud opens to customers") across `quantus-cloud` metadata and documentation (`ec0de86`, PR #11).

## [0.4.0] - 2026-11-26

### Changed
- Disclosed first-party Quantus Data API (`https://vibe-api.quantus.kr/v1/...`) and Quantus web links referenced by skills in `plugins/quantus-cloud/README.md` (`299c08e`, PR #10).
- Updated `plugins/quantus-cloud/.mcp.json` to use an absolute HTTPS URL (`https://vibe-api.quantus.kr/mcp/cloud`) for directory validation (`8f500f3`, PR #7).
- Aligned `docs/demo/README.md` with `readOnlyHint` annotations on the `/mcp/research` package (`fce023d`, PR #9).

## [0.3.0] - 2026-11-15

### Changed
- Consolidated plugin distribution into a single `quantus-cloud` plugin pointing to `https://vibe-api.quantus.kr/mcp/cloud` (`dcd5d30`, PR #3; `679ee27`, PR #4).
- Added recorded production demo videos for Claude (`quantus-cloud-claude-demo.mp4`) and ChatGPT/Codex research package (`quantus-cloud-chatgpt-demo.mp4`) under `docs/demo/` (`9a3abc5`, PR #6).

## [0.1.0] - 2026-11-01

### Added
- Initial public release of Quantus MCP plugin marketplace for Claude Code and OpenAI Codex with backtesting, market/financial data, and human-confirmed order card skills (`c7592d5`, `fa7ada8`, PR #1).
