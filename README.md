# StockDrifts MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-stockdrifts-stockdrifts-mcp-2b37414c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-stockdrifts-stockdrifts-mcp-2b37414c)


Ownership data for AI agents: rated US 13F funds with estimated average buy prices, company KPIs, earnings-call search, Japanese large-shareholding (5% rule) reports with rated investors, and Korean insider trades.

- **Hosted endpoint:** `https://mcp.stockdrifts.io/mcp` (Streamable HTTP)
- **Tools:** 33, all read-only
- **Auth:** sign in with a StockDrifts account (OAuth in Claude, ChatGPT, Claude Code and Codex), or send `Authorization: Bearer sd_live_...`
- **API keys:** https://app.stockdrifts.io/settings/mcp-api
- **Plan:** API and MCP access is part of Ultra ([pricing](https://www.stockdrifts.io/pricing))
- **Docs:** https://www.stockdrifts.io/mcp
- **Full tool reference for agents:** https://www.stockdrifts.io/llms-full.txt
- **REST API:** `https://api2.stockdrifts.io` ([OpenAPI spec](https://api2.stockdrifts.io/openapi.json)). Each MCP tool name is the REST operationId.
- **Registry name:** `io.stockdrifts/mcp`

This repository holds the connection configs, the registry manifest and an agent skill. StockDrifts hosts the server, so there is nothing to build or run.

## What is different about the data

| Dataset | What you get | Source |
|---|---|---|
| **Rated 13F funds** | 13F filers with 1 to 5 star ratings, holdings by quarter, quarter-over-quarter changes, sector exposure, and an estimated average buy price for each of a fund's 50 largest positions | SEC 13F filings |
| **Company KPIs** | Company-specific operating metrics per ticker, such as segment revenue, customer counts, net revenue retention and backlog, as quarterly and yearly series | Company filings |
| **Earnings calls** | Claims extracted from what executives and analysts said on calls, each with the speaker, the quarter and the quote it rests on | Earnings-call transcripts |
| **Japanese investors** | Large-shareholding (5% rule) reports per stock and per investor, an investor leaderboard with star ratings, and stocks where several investors are filing at once | EDINET |
| **Korean insiders** | Executive and major-shareholder trades, top insider buys and sells, an insider leaderboard, and pre-disclosed trading plans matched to their executions | DART |

Japanese 5% rule reports are filings by large shareholders. They are not the same thing as US director and officer trade reports.

More on each dataset: [13F dataset](https://www.stockdrifts.io/13f-dataset) · [KPI dataset](https://www.stockdrifts.io/kpi-dataset) · [Korean and Japanese insiders](https://www.stockdrifts.io/insiders) · [Data API](https://www.stockdrifts.io/data-api)

## Connect

### Claude Code

Sign in through the browser (`-s user` makes the server available in every project):

```bash
claude mcp add --transport http -s user stockdrifts https://mcp.stockdrifts.io/mcp
claude mcp login stockdrifts
```

Or use an API key:

```bash
claude mcp add --transport http -s user stockdrifts https://mcp.stockdrifts.io/mcp \
  --header "Authorization: Bearer sd_live_..."
```

Or install this repository as a plugin (server plus skill):

```
/plugin marketplace add Stockdrifts/stockdrifts-mcp
/plugin install stockdrifts@stockdrifts
```

### Claude (web and desktop) and ChatGPT

Add `https://mcp.stockdrifts.io/mcp` as a custom connector and sign in. In ChatGPT, untick OIDC under Advanced OAuth settings.

### Codex

```bash
codex mcp add stockdrifts --url https://mcp.stockdrifts.io/mcp
codex mcp login stockdrifts
```

### Cursor and other JSON-config clients

```json
{
  "mcpServers": {
    "stockdrifts": {
      "type": "http",
      "url": "https://mcp.stockdrifts.io/mcp",
      "headers": { "Authorization": "Bearer sd_live_..." }
    }
  }
}
```

Keep any file that contains your key out of version control.

### One-command installer

The [`@stockdrifts/cli`](https://www.npmjs.com/package/@stockdrifts/cli) package registers the server with Claude Code, Claude Desktop, Cursor or Codex and stores the key in `~/.stockdrifts/config.json` (mode 600), so no secret is written into the agent's own config:

```bash
npx -y @stockdrifts/cli@latest install all --key sd_live_...
npx -y @stockdrifts/cli@latest doctor
```

### REST

```bash
curl "https://api2.stockdrifts.io/v1/kr/insiders/top-buys?days=30" \
  -H "Authorization: Bearer sd_live_..."
```

## Example prompts

- "Which 5-star 13F funds hold NVDA in their top positions, and what is each fund's average buy price?"
- "What did Berkshire Hathaway add and cut last quarter?"
- "What did management say about pricing on their latest earnings call?"
- "Show Korean open-market insider buys above ₩1bn in the last 30 days."
- "Which pre-disclosed Korean insider buy plans have not been executed yet?"
- "Which Japanese stocks have several investors filing 5% reports at the same time?"
- "Give me the KPI history for this ticker."

## Tools

**US 13F funds**

| Tool | What it returns |
|---|---|
| `search_investors_us` | Find 13F filers by firm name and get each one's CIK, star rating, latest period and total value. Call it first: every fund tool takes a CIK |
| `get_investor_holdings_us` | One fund's portfolio for a quarter: up to its 50 largest positions with weight, change and estimated average buy price |
| `list_investor_periods_us` | One fund's recent 13F periods, newest first, with their largest positions |
| `get_investor_changes_us` | New, exited, added and trimmed positions between two quarters |
| `list_ticker_holders_us` | Funds with a ticker in their top 50 positions, sorted by position size |
| `screen_holdings_us` | Screen 13F holdings by period, ticker, value and rating |
| `get_investor_sector_exposure_us` | Sector-exposure history for one fund, newest quarter first |
| `screen_investor_sector_exposure_us` | Screen funds by sector concentration, such as the top biotech specialists |
| `get_investor_catalyst_record_us` | One fund's track record on binary events per sector, with best and worst calls |
| `screen_investor_catalyst_record_us` | Screen funds by their track record on binary events |

**Company KPIs and earnings calls**

| Tool | What it returns |
|---|---|
| `get_kpi` | Latest normalized KPI snapshot for one ticker |
| `search_transcripts` | Claims from earnings calls, searched by meaning, each with the company, quarter, speaker role and the quote it rests on |

**Japan (EDINET large-shareholding reports)**

| Tool | What it returns |
|---|---|
| `search_companies_jp` | Find JP companies by stock code, Japanese name or English name |
| `list_insider_filings_jp` | Shareholding-report filings for one JP ticker |
| `get_insider_summary_jp` | Aggregated shareholding summary for one JP ticker |
| `list_recent_filings_jp` | Recent JP filings across all tickers |
| `list_top_buys_jp` | Top JP tickers by aggregated buying over a window |
| `list_top_sells_jp` | Top JP tickers by aggregated selling over a window |
| `list_opportunities_jp` | Recent JP buy or initial filings whose price has not moved much yet |
| `list_leaderboard_jp` | Top JP investors by star rating and average return |
| `list_convergence_jp` | JP tickers where several investors are filing on the same name |
| `list_investor_filings_jp` | All JP filings made by one investor (EDINET code) |

**Korea (DART insider filings)**

| Tool | What it returns |
|---|---|
| `search_companies_kr` | Find KR companies by stock code, Korean name or English name |
| `list_insider_trades_kr` | Insider trades for one KR ticker |
| `get_insider_summary_kr` | Aggregated insider summary for one KR ticker |
| `list_recent_trades_kr` | Recent KR insider trades across all tickers |
| `list_top_buys_kr` | Top KR tickers by aggregated insider buying over a window |
| `list_top_sells_kr` | Top KR tickers by aggregated insider selling over a window |
| `list_opportunities_kr` | Recent KR open-market buys whose price has not moved much yet |
| `list_plans_kr` | Pre-disclosed (D005) trading plans: announced but not yet executed |
| `get_plan_executions_kr` | One D005 plan matched against its actual executions |
| `list_leaderboard_kr` | Top KR insiders by historical average return on their buys |

**Cross-market**

| Tool | What it returns |
|---|---|
| `screen_insiders` | Screen insider activity by country, date, value, role and ticker |

Full descriptions, parameters and caveats for every tool: https://www.stockdrifts.io/llms-full.txt

## Security

- Every tool is read-only. Nothing in this server writes, trades or changes account state.
- A request with neither a sign-in nor a key gets a 401, including listing tools.
- Send a key only in the `Authorization` header. Do not put it in a URL, where it can end up in logs and shell history.
- Rotate or revoke keys at https://app.stockdrifts.io/settings/mcp-api.
- Report a security issue through https://www.stockdrifts.io/support.

## Limits and errors

- Lists return a ranked slice with no paging: up to 50 rows market-wide, 100 for one company or fund, 20 for search. Market-wide lists cover the last 365 days; older history is per company or fund.
- Errors use one shape: `{"error": {"code", "message", "hint"}}`, with codes such as `unauthorized`, `forbidden`, `not_found`, `validation_error` and `rate_limited`.

## Data notes

- Value fields carry their currency in the name (`value_usd`, `value_krw`, `value_jpy`). Nothing is converted.
- 13F periods are accepted as `2026-Q2` or `2026-06-30`. Leave the period out to get the latest quarter on file.
- 13F data is quarterly, covers each fund's 50 largest positions and is filed up to 45 days after quarter end. Average buy prices are estimates.
- Return fields on Korean and Japanese rows were measured when the row was last updated, not live.
- No share prices, news or financial statements.
- The data is for research. It is not investment advice.

## License

The files in this repository are MIT licensed. Access to the StockDrifts API and the data it returns is a separate paid service under the StockDrifts [Terms](https://www.stockdrifts.io/legal/terms) and [Privacy Policy](https://www.stockdrifts.io/legal/privacy-policy).
