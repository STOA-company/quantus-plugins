# Quantus Cloud

Quantus Cloud rents you a cloud instance for your own quant and systematic-trading code. Claude Code, Claude and Codex reach it through one remote MCP server, `quantus-cloud` (`https://vibe-api.quantus.kr/mcp/cloud`). Sign in once in the browser (OAuth). No key is stored in any plugin file.

What you can ask in plain words:

- **Run your code on your own instance** — "deploy my strategy folder to a Quantus Cloud instance". Claude connects your account through a one-time Quantus link, uploads your code, waits for the server build and test, and starts the instance only after you confirm.
- **Watch and control it** — "show the status and latest logs of my instance", "roll back to the previous version", "stop it and keep its open orders". Every update, rollback or stop shows a preview first and runs only after you say yes. Stopping never sells your holdings.
- **Test the rule first on real data** — "backtest the 10 Korean stocks with the lowest PER, rebalanced monthly, over the longest period". You get the return, the maximum drawdown and the exact dates used.
- **Look up data** — Korean and US stock metrics, prices, factors and data coverage.

This connection does not create single buy or sell orders. For a one-off order, use Quantus Q: https://www.quantus.kr/en/q

Install on Claude Code: `/plugin marketplace add STOA-company/quantus-plugins`, then `/plugin install quantus-cloud@quantus`, then `/mcp` and sign in. On Codex: `codex plugin marketplace add STOA-company/quantus-plugins`, `codex plugin add quantus-cloud@quantus`, `codex mcp login quantus-cloud`. Full steps: [docs/INSTALL.md](../../docs/INSTALL.md).

## What this plugin runs, sends and fetches

In chat, all tool calls go only to the declared remote MCP server `quantus-cloud` (`https://vibe-api.quantus.kr/mcp/cloud`) via OAuth. This plugin contains no local scripts, hooks, or executable code.

- **Your code bundle** — when you deploy, Claude uploads the code bundle you choose to the upload address the server returns, then the server builds and tests it before anything starts. Keys, tokens and passwords are refused in instance settings.
- **Quantus Data API (`https://vibe-api.quantus.kr/v1/...`)** — when you ask to download raw daily prices or datasets into your own Python environment, the `quantus-data` skill shows example snippets that use a Quantus API key you keep locally (never pasted into chat, stored in plugin files, or sent to `/mcp/cloud`).
- **Quantus web pages (`https://www.quantus.kr/cloud`, `https://www.quantus.kr/ko/q`, `https://www.quantus.kr/en/q`, `https://www.quantus.kr/ko/support`)** — skills link you to the Quantus Cloud pass page, to Quantus Q, and to Quantus Support when needed.

Past backtest results do not guarantee future returns, and Quantus does not give investment advice. Support: https://www.quantus.kr/ko/support · Terms: https://www.quantus.kr/ko/terms · Privacy: https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5
