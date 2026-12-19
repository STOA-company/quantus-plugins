# Quantus Cloud

Ask “Can I rent a Quantus Cloud instance?” in Claude Code or Codex. When rentals open, you can upload your own code, start it, check logs and status, and stop the instance. You can also explore Korean and US stock data and backtest an idea over the available history.

퀀터스 클라우드 인스턴스 대여가 열리면 내 코드를 올리고 실행한 뒤 상태와 로그를 확인하고 인스턴스를 멈출 수 있습니다. 국내·미국 주식 데이터 조회와 백테스트도 지원합니다. 과거 성과는 미래 결과와 다를 수 있습니다.

Quantus OAuth connects requests to your account so the service can check your access to instances and data.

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

Installed the older `quantus` or `quantus-research` plugin, or added `https://vibe-api.quantus.kr/mcp/research` as a custom connector? Remove it first, then install `quantus-cloud` (otherwise you sign in twice).

More: [docs/INSTALL.md](docs/INSTALL.md) · Web guide: https://www.quantus.kr/ko/mcp

## Support and policies

Support https://www.quantus.kr/ko/support · Terms https://www.quantus.kr/ko/terms · Privacy https://stoa-investment.notion.site/21861431004880568c23d62d5421b2c5

Plugin files are MIT-licensed (see [LICENSE](LICENSE)). Quantus Terms cover the data and service.
