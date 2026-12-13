# 설치 · Install — Quantus Cloud MCP

서버 등록은 **클라이언트당 한 곳뿐**이다. 플러그인이나 확장을 쓸 때 같은 MCP 서버(`https://vibe-api.quantus.kr/mcp/cloud`)를 수동으로 중복 등록하지 않는다(같은 서버가 두 번 등록되어 로그인을 두 번 하게 된다).

- 원격 MCP 서버 주소: `https://vibe-api.quantus.kr/mcp/cloud` (Streamable HTTP + OAuth 2.1)
- 에이전트용 한 페이지 설치 안내: [`install.md`](../install.md)
- 공식 MCP 레지스트리 매니페스트: [`server.json`](../server.json) (`io.github.STOA-company/quantus-cloud`)
- 웹 안내: https://www.quantus.kr/mcp · https://www.quantus.kr/cloud · https://www.quantus.kr/llms.txt

---

## 한국어

퀀터스 클라우드 MCP 서버(`quantus-cloud`, `https://vibe-api.quantus.kr/mcp/cloud`)는 **한국·미국 주식(KOSPI·KOSDAQ·미국) 백테스트**, **재무·팩터 데이터(PER·PBR·시총 등) 조회·스크리닝**, **퀀터스 클라우드 인스턴스 대여**(내 코드 올리기·시작·로그·상태·멈추기 — 퀀터스 클라우드가 고객에게 열리면 보임), **주문 확인 카드**(주문은 퀀터스 화면에서 확인을 눌러야만 나가며, 그때 고객이 퀀터스에 연결한 증권사[한국투자증권·DB증권]의 공식 API를 통해 본인 계좌에서 주문이 나감)를 제공합니다.

### Claude Code (플러그인)

```text
/plugin marketplace add STOA-company/quantus-plugins
/plugin install quantus-cloud@quantus
```

그다음 `/mcp` → `quantus-cloud` → 인증(브라우저에서 퀀터스 로그인 한 번). 이제 이렇게 말해 보세요.
- «삼성전자 가장 긴 기간으로 백테스트»
- «국내 반도체 PER 하위 10종목 백테스트, 가능한 가장 긴 기간으로»
- «내 계좌로 삼성전자 1주 사 줘» → 확인 카드 링크가 나옵니다. 주문은 퀀터스 화면에서 확인을 눌러야만 나갑니다. 그때 고객이 퀀터스에 연결한 증권사(한국투자증권·DB증권)의 공식 API를 통해 본인 계좌에서 주문이 나갑니다.
- «내 노트북 파이썬에서 퀀터스 데이터 받는 법»

다른 주소로 붙이려면 Claude Code를 시작하기 전에 `export QUANTUS_MCP_URL=<MCP 주소>` (기본은 `https://vibe-api.quantus.kr/mcp/cloud`).
플러그인 없이 MCP만 쓰려면 한 줄: `claude mcp add --transport http quantus-cloud https://vibe-api.quantus.kr/mcp/cloud` (플러그인과 같이 쓰지 않는다).

### OpenAI Codex (플러그인)

```bash
codex plugin marketplace add STOA-company/quantus-plugins
codex plugin add quantus-cloud@quantus
```

설치 뒤 `codex mcp list`에 `quantus-cloud`가 «Not logged in»으로 보이면 정상이다. 새 세션을 열고 `codex mcp login quantus-cloud`로 로그인한다. Codex 쪽 주소는 운영 고정이다 — 환경 변수로 덮이지 않는다.

플러그인 없이 `~/.codex/config.toml`만으로 쓰려면:

```toml
[mcp_servers.quantus-cloud]
url = "https://vibe-api.quantus.kr/mcp/cloud"
```

저장 뒤 `codex mcp login quantus-cloud` (OAuth가 기본). 다른 주소로 붙이려면 플러그인을 깔지 않고(또는 `codex plugin remove quantus-cloud@quantus` 뒤) 위 `url`을 그 주소로 둔다.

### Gemini CLI (확장 · Extension)

```bash
gemini extensions install https://github.com/STOA-company/quantus-plugins
```

설치 뒤 Gemini CLI를 다시 시작하고 브라우저에서 퀀터스 OAuth 로그인을 한 번 완료한다(필요하면 `/mcp auth quantus-cloud`). 이 확장은 저장소 루트의 [`gemini-extension.json`](../gemini-extension.json), [`GEMINI.md`](../GEMINI.md), 그리고 [`skills/`](../skills/)를 함께 등록한다.

확장 없이 `~/.gemini/settings.json` 또는 `.gemini/settings.json`에 직접 등록하려면(`httpUrl`이 Streamable HTTP 키다):

```json
{
  "mcpServers": {
    "quantus-cloud": {
      "httpUrl": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

### Cursor (한 번 클릭 설치 · `.cursor/mcp.json`)

- **웹 한 번 클릭 설치**: [Add to Cursor](https://cursor.com/install-mcp?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D)
- **Cursor 딥링크 직접 열기**:
  ```text
  cursor://anysphere.cursor-deeplink/mcp/install?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D
  ```
- **수동 설정**: 작업 폴더의 `.cursor/mcp.json`(저장소 루트 [`.cursor/mcp.json`](../.cursor/mcp.json) 참고) 또는 전역 `~/.cursor/mcp.json`에 아래를 넣고 Cursor Settings › Tools & Integrations › MCP에서 `quantus-cloud` OAuth 로그인을 완료한다.

```json
{
  "mcpServers": {
    "quantus-cloud": {
      "url": "https://vibe-api.quantus.kr/mcp/cloud"
    }
  }
}
```

### `npx skills` (스킬만 여러 AI 도구에 설치)

Claude Code·Codex·Cursor·Gemini CLI·OpenCode 등 Agent Skills 호환 도구에 `quantus-backtest`, `quantus-data`, `quantus-order` 스킬을 한 번에 설치한다:

```bash
npx skills add STOA-company/quantus-plugins
```

설치 전 목록 확인: `npx skills add STOA-company/quantus-plugins --list`. 스킬은 안내 문서를 설치하므로, 원격 MCP 서버(`https://vibe-api.quantus.kr/mcp/cloud`)도 사용 중인 도구에 함께 연결한다.

### 에이전트용 `install.md`

AI 코딩 에이전트에게 설치를 맡길 때는 저장소 루트의 [`install.md`](../install.md)(`https://raw.githubusercontent.com/STOA-company/quantus-plugins/main/install.md`)를 바로 읽게 한다.

### claude.ai · Claude 데스크톱 · ChatGPT (커넥터)

- **claude.ai · Claude 데스크톱** (도구만, 스킬 없음): 설정 › 커넥터 › 사용자 지정 커넥터 추가 › 주소 `https://vibe-api.quantus.kr/mcp/cloud` › 추가 뒤 Connect로 퀀터스에 로그인한다(Team/Enterprise는 Owner가 조직 설정 › 커넥터에서 먼저 추가). 근거: https://claude.com/docs/connectors/custom/add-unlisted.md
- **ChatGPT**: 설정 › Apps & Connectors에서 Quantus Cloud 커넥터를 연결하거나 사용자 지정 MCP 주소 `https://vibe-api.quantus.kr/mcp/cloud`를 추가한 뒤 OAuth 로그인한다.

### 공식 MCP 레지스트리 (`server.json`)

저장소 루트 [`server.json`](../server.json)은 공식 MCP 레지스트리 스키마(`2025-12-11`)에 맞춰 작성되어 있으며, 서버 이름은 `io.github.STOA-company/quantus-cloud`, 원격 전송은 `streamable-http`(`https://vibe-api.quantus.kr/mcp/cloud`)다.

### 예전 판(`quantus` · `quantus-research`)을 깔았다면

이름이 `quantus-cloud` 하나로 바뀌었다. 예전 판이 남아 있으면 서버가 두 개로 보여 로그인을 두 번 하게 된다: `/plugin uninstall quantus@quantus`·`/plugin uninstall quantus-research@quantus`(Codex는 `codex plugin remove quantus@quantus`·`codex plugin remove quantus-research@quantus`, 직접 붙였다면 `claude mcp remove quantus`·`claude mcp remove quantus-cloud`, claude.ai·데스크톱에 커스텀 커넥터 `…/mcp/research`를 붙였다면 설정 › 커넥터에서 지움) 뒤 위 설치를 한다.

### 데이터 API 키 (내 파이썬용)

키는 퀀터스 웹에 로그인한 뒤 발급된다(MCP 로그인만으로는 키가 나오지 않는다). 키를 대화에 붙여 넣지 말고 환경 변수 `QUANTUS_API_KEY`로 넣는다. 내려받기로 안내하는 것은 가격 일봉(`prices_daily`)·재무·팩터(PER·PBR·시총·모멘텀)·백테스트 결과·DART 재무 금액·공시·내부자·주문 연결이다. 응답에 `attribution`(원천 이름)이 있으면 고객에게 같이 보여 주고, `source_disabled`를 받으면 «이 원천은 지금 제공이 멈췄습니다»라고 말하며 같은 값을 대화 표로 우회해 깔지 않는다. 이 변경 전에 발급한 키는 가격 범위가 없으니 가격이 필요하면 키를 새로 발급한다. 가격 원값 표는 대화에 깔지 않고 파이썬으로 받는 길을 안내한다 — `quantus-data` 스킬 참고.

---

## English

Quantus Cloud exposes one remote **Model Context Protocol (MCP)** server at `https://vibe-api.quantus.kr/mcp/cloud` (Streamable HTTP + OAuth 2.1) for **Korean (KOSPI, KOSDAQ) and US stock backtesting**, **financials and PER/PBR factor screening**, **cloud instance rental** (upload and run your own code — appear once Quantus Cloud opens to customers), and **human-confirmed order cards**. Register the server in only one place per client to avoid duplicate OAuth prompts.

- **Claude Code**: `/plugin marketplace add STOA-company/quantus-plugins`, then `/plugin install quantus-cloud@quantus`, then `/mcp` → `quantus-cloud` → sign in once in the browser. Do not also run `claude mcp add`. To use another address, `export QUANTUS_MCP_URL=<MCP URL>` before starting Claude Code.
- **OpenAI Codex**: `codex plugin marketplace add STOA-company/quantus-plugins`, `codex plugin add quantus-cloud@quantus`, then `codex mcp login quantus-cloud`. Without the plugin, put `[mcp_servers.quantus-cloud]` and `url = "https://vibe-api.quantus.kr/mcp/cloud"` in `~/.codex/config.toml`.
- **Gemini CLI**: `gemini extensions install https://github.com/STOA-company/quantus-plugins`, restart Gemini CLI, and sign in via browser OAuth (`/mcp auth quantus-cloud`). Manual config in `~/.gemini/settings.json` uses `"httpUrl": "https://vibe-api.quantus.kr/mcp/cloud"`.
- **Cursor**: Click [Add to Cursor](https://cursor.com/install-mcp?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D), open `cursor://anysphere.cursor-deeplink/mcp/install?name=quantus-cloud&config=eyJ1cmwiOiJodHRwczovL3ZpYmUtYXBpLnF1YW50dXMua3IvbWNwL2Nsb3VkIn0%3D`, or copy [`.cursor/mcp.json`](../.cursor/mcp.json) to `.cursor/mcp.json` or `~/.cursor/mcp.json`.
- **`npx skills`**: Run `npx skills add STOA-company/quantus-plugins` to install `quantus-backtest`, `quantus-data`, and `quantus-order` from `skills/` into any Agent Skills-compatible client, then connect `https://vibe-api.quantus.kr/mcp/cloud`.
- **Agent-friendly `install.md`**: Hand [`install.md`](../install.md) (`https://raw.githubusercontent.com/STOA-company/quantus-plugins/main/install.md`) to your coding agent.
- **claude.ai / Claude Desktop**: Settings › Connectors › Add custom connector › `https://vibe-api.quantus.kr/mcp/cloud` (tools only, no skills).
- **ChatGPT**: Settings › Apps & Connectors › connect Quantus Cloud (or custom MCP URL `https://vibe-api.quantus.kr/mcp/cloud`).
- **Official MCP Registry**: [`server.json`](../server.json) (`io.github.STOA-company/quantus-cloud`, Streamable HTTP remote).

Orders are only ever a confirm-card link. Orders go out only after you press confirm on the Quantus screen; they are then placed in your own brokerage account (Korea Investment & Securities or DB Securities) through the official brokerage API you connected in Quantus. Quantus Data API keys: issue them on the Quantus web after login and pass them via `QUANTUS_API_KEY`, never in chat. Past backtest results do not guarantee future returns, and Quantus does not give investment advice.

Quantus (Quantus Technologies Inc., https://www.quantus.kr) is a Korean AI investing & quant platform — unrelated to Quantus Network (QTC).
