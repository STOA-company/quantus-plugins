# Quantus Cloud

Ask “Can I rent a Quantus Cloud instance?” Once rentals are available, you can upload your own code, start it, check status and logs, and stop the instance. If the rental tools are unavailable, the plugin tells you before you send any files.

Sign in with Quantus OAuth so Quantus can check which instances and datasets your account can access.

## Connect

- Claude Code — run `/plugin marketplace add STOA-company/quantus-plugins`, then `/plugin install quantus-cloud@quantus`. Open `/mcp`, select quantus-cloud and sign in.
- Codex — run `codex plugin marketplace add STOA-company/quantus-plugins`, then `codex plugin add quantus-cloud@quantus` and `codex mcp login quantus-cloud`.

The plugin sends tool inputs, including code you choose to upload, to `https://vibe-api.quantus.kr/mcp/cloud`. Review the files and remove credentials before uploading. Skill instructions ship with the plugin.

## Explore the data

Try “Show me NVDA’s financial snapshot” or “Backtest the ten Korean stocks with the lowest positive PER, rebalanced monthly.” Check the dates and assumptions in the result. Historical performance cannot predict future returns.

[Support](https://www.quantus.kr/ko/support) · [Terms](https://www.quantus.kr/ko/terms) · [Privacy](https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5)
