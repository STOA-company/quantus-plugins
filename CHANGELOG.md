# Changelog

## 0.5.1

- Removed the unlaunched `quantus-instance` cloud rental/code-upload skill and placeholder rental wording so the plugin ships strictly live read-only Korean/US stock data and historical backtest skills.
- Separated Codex plugin metadata (`plugins/quantus-cloud-codex/`) from the Claude Code directory package (`plugins/quantus-cloud/`) to eliminate cross-vendor packaging bleed.
- Added root install surfaces synced to `0.5.1` (`gemini-extension.json`, `GEMINI.md`, `.cursor/mcp.json`, `server.json`, `install.md`) without modifying `plugins/quantus-cloud/` or adding root `skills/`.

## 0.5.0

- Added a skill for instance rental, code uploads, status, logs and stopping an instance when those tools are available.
- Replaced the order skill and separate data download setup with a single Quantus OAuth connection for cloud access, data queries and backtests.
- Removed both legacy demo videos from the repository.
