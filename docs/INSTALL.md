# 설치 · Install — Quantus Cloud


서버 등록은 **플러그인이 하는 한 곳뿐**이다. 플러그인을 쓸 때 `claude mcp add` 를 따로 하지 않는다(같은 서버가 두 번 등록되어 로그인을 두 번 하게 된다).

## 한국어

퀀터스 OAuth로 로그인하면 본인 계정의 데이터 및 백테스트 접근 권한을 확인합니다. 서버 주소는 `https://vibe-api.quantus.kr/mcp/cloud`입니다.

### Claude Code
    /plugin marketplace add STOA-company/quantus-plugins
    /plugin install quantus-cloud@quantus

그다음 `/mcp` → quantus-cloud → 인증(브라우저에서 퀀터스 로그인 한 번). 이제 이렇게 말해 보세요.
- «엔비디아 재무 지표를 보여 줘»
- «삼성전자 가장 긴 기간으로 백테스트»


### Codex
    codex plugin marketplace add STOA-company/quantus-plugins
    codex plugin add quantus-cloud@quantus

설치 뒤 `codex mcp list` 에 quantus-cloud 가 «Not logged in» 으로 보이면 정상이다. 새 세션을 열고 `codex mcp login quantus-cloud` 로 로그인한다. Codex 쪽 주소는 운영 고정이다 — 환경 변수로 덮이지 않는다.

플러그인 없이 `~/.codex/config.toml` 만으로 쓰려면:

    [mcp_servers.quantus-cloud]
    url = "https://vibe-api.quantus.kr/mcp/cloud"

저장 뒤 `codex mcp login quantus-cloud` (OAuth 가 기본). 다른 주소로 붙이려면 플러그인을 깔지 않고(또는 `codex plugin remove quantus-cloud@quantus` 뒤) 위 `url` 을 그 주소로 둔다. 스킬만 쓰려면 `plugins/quantus-cloud-codex/skills/*` 를 `~/.agents/skills/` 로 복사하거나 링크한다.

### claude.ai · Claude 데스크톱 (플러그인 없이 커넥터로)
설정 › 커넥터 › 사용자 지정 커넥터 추가 › 주소 `https://vibe-api.quantus.kr/mcp/cloud` › 추가 뒤 Connect 로 퀀터스에 로그인한다(Team/Enterprise 는 Owner 가 조직 설정 › 커넥터에서 먼저 추가). 이 길은 MCP 도구만 붙는다 — 스킬은 Claude Code·Codex 플러그인에만 있다. 근거: https://claude.com/docs/connectors/custom/add-unlisted.md

### Gemini CLI, Cursor, VS Code
- Gemini CLI: `gemini extensions install https://github.com/STOA-company/quantus-plugins` 실행 뒤 `/mcp auth quantus-cloud` 로 브라우저에서 로그인한다.
- Cursor: `.cursor/mcp.json` 을 쓰거나 [install.md](../install.md) 의 원클릭 설치 링크를 열어 브라우저에서 로그인한다.
- VS Code: `mcp.json` 최상위 키는 `mcpServers` 가 아니라 `servers` 다. 예시는 [install.md](../install.md) 에 있다.
- 전체 클라이언트 안내와 MCP Registry 메타데이터는 [install.md](../install.md), [server.json](../server.json) 에서 본다.

### 예전 판(quantus · quantus-research)을 깔았다면
이름이 `quantus-cloud` 하나로 바뀌었다. 예전 판이 남아 있으면 서버가 두 개로 보여 로그인을 두 번 하게 된다: `/plugin uninstall quantus@quantus`·`/plugin uninstall quantus-research@quantus`(Codex 는 `codex plugin remove quantus@quantus`·`codex plugin remove quantus-research@quantus`, 직접 붙였다면 `claude mcp remove quantus`·`claude mcp remove quantus-cloud`, claude.ai·데스크톱에 커스텀 커넥터 `…/mcp/research` 를 붙였다면 설정 › 커넥터에서 지움) 뒤 위 설치를 한다.

## English
Claude Code: `/plugin marketplace add STOA-company/quantus-plugins` then `/plugin install quantus-cloud@quantus`, then `/mcp` → quantus-cloud → sign in once in the browser. Do not also run `claude mcp add` (double registration).

Codex: `codex plugin marketplace add STOA-company/quantus-plugins`, `codex plugin add quantus-cloud@quantus`, then `codex mcp login quantus-cloud`. Without the plugin, put `[mcp_servers.quantus-cloud]` `url = "https://vibe-api.quantus.kr/mcp/cloud"` in `~/.codex/config.toml`.

claude.ai / Claude Desktop: Settings > Connectors > Add custom connector > `https://vibe-api.quantus.kr/mcp/cloud` (tools only, no skills).

Gemini CLI, Cursor, VS Code (top-level `servers`), and MCP Registry (`server.json`): see [install.md](../install.md).
