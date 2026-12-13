# Quantus Cloud MCP — Korean & US Stock Backtesting, Financial Data, and Order Confirm Cards for AI

**Quantus Cloud** connects AI assistants and coding agents — **Claude Code, OpenAI Codex, Gemini CLI, Cursor, claude.ai, Claude Desktop, ChatGPT, and any Streamable HTTP MCP client** — to a single remote **Model Context Protocol (MCP)** server (`https://vibe-api.quantus.kr/mcp/cloud`, Streamable HTTP + OAuth).

Test an investing idea on real **Korean stock market (KOSPI, KOSDAQ) and US stock** data without writing code, run **PER/PBR factor screening** and financial lookups, and turn an order sentence into a **human-confirmed order card**. Cloud instance rental tools (rent an instance to upload and run your own code: upload, start, logs, status, stop) appear once Quantus Cloud opens to customers. Sign in to Quantus once via OAuth in your browser, then ask in plain words — *"backtest the 10 Korean stocks with the lowest PER, rebalanced monthly, over the longest period"* — and get returns, maximum drawdown, and the exact period used. Orders go out only after you press confirm on the Quantus screen; they are then placed in your own brokerage account (Korea Investment & Securities or DB Securities) through the official brokerage API you connected in Quantus. Past backtest results do not guarantee future returns, and Quantus does not give investment advice.

**퀀터스 클라우드 MCP**는 **클로드 코드(Claude Code)·코덱스(Codex)·제미나이 CLI(Gemini CLI)·커서(Cursor)·claude.ai·ChatGPT** 안에서 투자 생각을 실제 **한국·미국 주식(KOSPI·KOSDAQ·미국)** 데이터로 바로 검증(백테스트)하고, **재무·팩터 데이터**를 조회하며, 주문 문장을 **한국투자증권·DB증권 공식 API 주문 확인 카드**로 바꿔 줍니다. 퀀터스 클라우드 인스턴스 대여(내 코드 올리기·시작·로그·상태·멈추기) 도구는 퀀터스 클라우드가 고객에게 열리면 보입니다. 퀀터스에 한 번 로그인하고 «PER 낮은 국내 10종목 매달 바꾸면 가장 긴 기간 동안 어땠어?» 처럼 말하면, 수익률·최대 낙폭·실제로 쓴 기간을 보여 줍니다. 주문은 퀀터스 화면에서 확인을 눌러야만 나갑니다. 그때 고객이 퀀터스에 연결한 증권사(한국투자증권·DB증권)의 공식 API를 통해 본인 계좌에서 주문이 나갑니다. 과거 백테스트 결과는 미래 수익을 보장하지 않으며, 투자 권유가 아닌 정보 도구입니다.

---

## Install Surfaces at a Glance

| Client / Surface | Install Method | Includes Skills |
|---|---|---|
| **Claude Code** | `/plugin marketplace add STOA-company/quantus-plugins` → `/plugin install quantus-cloud@quantus` | Yes |
| **OpenAI Codex** | `codex plugin marketplace add STOA-company/quantus-plugins` → `codex plugin add quantus-cloud@quantus` | Yes |
| **Gemini CLI** | `gemini extensions install https://github.com/STOA-company/quantus-plugins` | Yes |
| **Cursor** | [Add to Cursor](https://cursor.com/install-mcp?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D) · `.cursor/mcp.json` | Add via `npx skills` |
| **`npx skills`** | `npx skills add STOA-company/quantus-plugins` | Yes (skills only) |
| **Agent `install.md`** | [`install.md`](install.md) (machine- & agent-readable install guide) | Reference |
| **Official MCP Registry** | [`server.json`](server.json) (`io.github.STOA-company/quantus-cloud`) | Metadata |
| **claude.ai / Claude Desktop / ChatGPT** | Custom Connector URL: `https://vibe-api.quantus.kr/mcp/cloud` | Tools only |

---

## Quick Install

### Cursor (One-Click Install)

[![Install MCP Server in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D)

Direct Cursor deeplink URI:
```text
cursor://anysphere.cursor-deeplink/mcp/install?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D
```

Or copy [`.cursor/mcp.json`](.cursor/mcp.json) into your workspace (`.cursor/mcp.json`) or global config (`~/.cursor/mcp.json`), then sign in once via OAuth in Cursor MCP settings.

### Claude Code (Plugin)

```text
/plugin marketplace add STOA-company/quantus-plugins
/plugin install quantus-cloud@quantus
```

Then run `/mcp` → `quantus-cloud` → sign in once in your browser.

### OpenAI Codex (Plugin)

```bash
codex plugin marketplace add STOA-company/quantus-plugins
codex plugin add quantus-cloud@quantus
codex mcp login quantus-cloud
```

### Gemini CLI (Extension)

```bash
gemini extensions install https://github.com/STOA-company/quantus-plugins
```

Restart Gemini CLI and sign in once in your browser when prompted (or run `/mcp auth quantus-cloud`). Uses [`gemini-extension.json`](gemini-extension.json), [`GEMINI.md`](GEMINI.md), and [`skills/`](skills/).

### `npx skills` (Any Agent Skills Client)

```bash
npx skills add STOA-company/quantus-plugins
```

Installs `quantus-backtest`, `quantus-data`, and `quantus-order` from [`skills/`](skills/) into Claude Code, Codex, Cursor, Gemini CLI, OpenCode, and other Agent Skills clients. Configure the remote MCP server (`https://vibe-api.quantus.kr/mcp/cloud`) in your client alongside the skills.

### Agent-Friendly `install.md`

Give your AI coding agent the machine-readable install guide directly:

- File: [`install.md`](install.md)
- Raw URL: `https://raw.githubusercontent.com/STOA-company/quantus-plugins/main/install.md`

### claude.ai, Claude Desktop, ChatGPT & Raw Streamable HTTP MCP

- **claude.ai / Claude Desktop** (tools only, no skills): **Settings › Connectors › Add custom connector** › `https://vibe-api.quantus.kr/mcp/cloud` › Connect.
- **ChatGPT**: **Settings › Apps & Connectors** › connect **Quantus Cloud** (or add custom MCP URL `https://vibe-api.quantus.kr/mcp/cloud`).
- **Official MCP Registry manifest**: [`server.json`](server.json) (`io.github.STOA-company/quantus-cloud`, Streamable HTTP remote `https://vibe-api.quantus.kr/mcp/cloud`).

> Installed the older `quantus` or `quantus-research` plugin, or added `https://vibe-api.quantus.kr/mcp/research` as a custom connector? Remove it first, then install `quantus-cloud` (otherwise you sign in twice).

---

## What It Does

| Server | Transport & Auth | Capabilities |
|---|---|---|
| `quantus-cloud` (`https://vibe-api.quantus.kr/mcp/cloud`) | Remote MCP server (`streamable-http` + OAuth 2.1) | **Korean (KOSPI, KOSDAQ) & US stock backtesting** · **Financials, prices, PER/PBR factor screening & data coverage** · **Cloud instance rental** for your own code (upload, start, logs, status, stop — appear once Quantus Cloud opens to customers) · **Human-confirmed order cards** (orders go out only after you press confirm on the Quantus screen, placed in your own Korea Investment & Securities or DB Securities account through the official brokerage API you connected in Quantus) |

---

## Docs, Changelog & Links

- Detailed bilingual install guide: [docs/INSTALL.md](docs/INSTALL.md)
- Machine-readable agent install guide: [install.md](install.md)
- Release notes / patchlog: [CHANGELOG.md](CHANGELOG.md)
- Demo videos: [docs/demo/README.md](docs/demo/README.md)
- Web guides & LLM index: [quantus.kr/mcp](https://www.quantus.kr/mcp) · [quantus.kr/cloud](https://www.quantus.kr/cloud) · [quantus.kr/llms.txt](https://www.quantus.kr/llms.txt)

## Support and Policies

Support https://www.quantus.kr/ko/support · Terms https://www.quantus.kr/ko/terms · Privacy https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5

No API keys or secrets are stored in this repository: MCP sign-in is OAuth in your browser. Plugin and extension files are MIT-licensed (see [LICENSE](LICENSE)); Quantus data and services are covered by the Quantus Terms.

Quantus (Quantus Technologies Inc., https://www.quantus.kr) is a Korean AI investing & quant platform — unrelated to Quantus Network (QTC).
