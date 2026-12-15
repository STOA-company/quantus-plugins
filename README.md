# Quantus Cloud — rent an instance for your quant code, right from your AI chat

**Quantus Cloud** rents you a cloud instance for your own quant and systematic-trading code. From Claude or Codex, backtest your rule on real Korean and US market data, deploy the code to your own instance, and follow its status, logs and order records. Every deploy, update, rollback or stop shows a preview first and runs only after you confirm. Past backtest results do not guarantee future returns, and Quantus does not give investment advice.

퀀터스 클라우드는 내 퀀트·시스템 트레이딩 코드를 돌릴 클라우드 인스턴스를 빌려 줍니다. Claude·Codex 대화에서 내 규칙을 실제 국내·미국 데이터로 백테스트하고, 코드를 내 인스턴스에 올리고, 상태·로그·주문 기록을 확인할 수 있습니다. 올리기·바꾸기·되돌리기·멈추기는 모두 미리보기를 먼저 보여 주고, 확인을 받은 뒤에만 실행합니다. 과거 백테스트 결과는 미래 수익을 보장하지 않으며, 투자 권유가 아닌 정보 도구입니다.

## What it does

| Plugin | Server | Tools |
|---|---|---|
| `quantus-cloud` | `https://vibe-api.quantus.kr/mcp/cloud` | Quantus Cloud instances for your own code (connect, deploy, status, logs, order records, update, rollback, stop — each change runs only after you confirm) · backtests, metrics, prices, factors, data coverage |

For a one-off buy or sell, use Quantus Q: https://www.quantus.kr/en/q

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

No API keys or secrets are stored in this repository: sign-in is OAuth in your browser. Plugin files are MIT-licensed (see [LICENSE](LICENSE)); Quantus data and service are covered by the Quantus Terms.
