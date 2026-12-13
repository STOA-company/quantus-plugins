# Quantus Cloud — Gemini CLI Extension

This extension connects Gemini CLI to **Quantus Cloud** via the remote Model Context Protocol (MCP) server `quantus-cloud` (`https://vibe-api.quantus.kr/mcp/cloud`, Streamable HTTP + OAuth 2.1).

## Authentication
- No API key is stored in this extension or repository.
- On first use, sign in once in your browser via OAuth (or run `/mcp auth quantus-cloud` if prompted).
- If `quantus-cloud` tools are missing, ask the user to authenticate the `quantus-cloud` MCP server in Gemini CLI and stop without inventing tool calls or numbers.

## Capabilities & Operating Rules
1. **Backtesting (`quantus-backtest` skill)**:
   - Supports Korean stocks (KOSPI, KOSDAQ) and US stocks.
   - If the user does not specify a date range, run over the longest period the data allows after checking actual coverage with `catalog_fields` and `coverage_check`. Never guess start dates or fabricate metrics.
   - Report summary metrics (return, maximum drawdown, exact start and end dates, and strategy assumptions). Do not dump raw daily price tables in chat.
2. **Market, Financial & Factor Data (`quantus-data` skill)**:
   - Use `catalog_fields`, `list_metrics`, `get_stock_snapshot`, `get_metric_history`, `screen_stocks`, `check_selection_rule`, `data_factors`, `data_universe`, and `coverage_check`.
   - Preserve any `attribution` field returned by tools. If a tool returns `source_disabled`, state plainly that the data source is currently paused and do not work around it.
   - For downloading raw daily price series into local Python, direct the user to the Quantus Data API with a locally configured `QUANTUS_API_KEY` environment variable (never pasted into chat).
3. **Human-Confirmed Order Cards (`quantus-order` skill)**:
   - Use `quantus_propose_order` only for a single buy/sell request. Never execute or claim to execute an order from chat.
   - Always state clearly: orders go out only after you press confirm on the Quantus screen; they are then placed in your own brokerage account (Korea Investment & Securities or DB Securities) through the official brokerage API you connected in Quantus.
   - Never ask for brokerage keys, passwords, or account numbers.
4. **Cloud Instance Rental**:
   - Cloud instance rental tools (upload and run your own code: upload, start, logs, status, stop) appear once Quantus Cloud opens to customers. Only reference `cloud_*` tools if they are present in the connected MCP tool list.

## Disclosures
- Past backtest results do not guarantee future returns, and Quantus does not give investment advice.
- Quantus (Quantus Technologies Inc., https://www.quantus.kr) is a Korean AI investing & quant platform — unrelated to Quantus Network (QTC).
