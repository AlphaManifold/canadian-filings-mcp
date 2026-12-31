# AlphaManifold Canadian Corporate Filings MCP

Read-only **Streamable HTTP** Model Context Protocol (MCP) server for Canadian public-company regulatory disclosures across **TSX**, **TSXV**, **CSE**, and **Cboe Canada (NEO)**, including **260+ delisted historical corporate issuers** back to 1997.

- **Live MCP Endpoint:** `https://mcp.alphamanifold.ca/mcp`
- **Documentation:** [alphamanifold.ca/docs/mcp](https://alphamanifold.ca/docs/mcp)
- **Get a Free API Key:** [alphamanifold.ca/app/](https://alphamanifold.ca/app/) (`Account & Settings -> Profile -> MCP API Key`)

## What It Covers

- **3,250+ Canadian public corporate issuers** (TSX, TSXV, CSE, Cboe Canada / NEO, plus 260+ delisted historical issuers; ETFs, mutual funds, and CDRs are excluded).
- **1.93M+ indexed filings** across 12 canonical `FilingGroup` categories (Financial Statements, MD&A, AIF, NI 43-101 Technical Reports, Material Change Reports, News Releases, Prospectuses, Proxy Materials, Material Contracts, and more) in English and French.
- **10M+ extracted financial tables** with typed 2D cell coordinates, explicit `rowSpan`/`colSpan`, header flags, `(^n)`/`(_n)` script escapes, TSV previews, verification status flags, and pinpoint `citationUrl` links to the source PDF page.
- **470,000+ linked cross-period table chains** for stepping across quarterly and annual statements.
- **Strict point-in-time `asOfDate` filtering** on every tool (`YYYY-MM-DD` inclusive through `23:59:59.999Z` UTC, or ISO-8601 UTC exclusive timestamp) over `submittedDate` and ingestion timestamps to prevent look-ahead bias.

---

## Authentication & Quotas

1. Create a free account at [alphamanifold.ca/app/](https://alphamanifold.ca/app/).
2. Open **Profile -> MCP API Key** and generate a Bearer key (`am_live_<key_id>_<secret>`).
3. Pass it as an HTTP header on every request:
   `Authorization: Bearer am_live_<your_key>`

| Plan | Price (CAD) | Rolling 30-Day UTC Tool Calls | Rate Limits |
| :--- | :--- | :--- | :--- |
| **Free** | `$0` | `150` MCP tool calls / 30 days | `20 req/min` (burst `8`), max `4` concurrent |
| **Starter** | `$29/mo` (`$288/yr` annual) | `500` MCP tool calls / 30 days (+ optional extra credits at `2` credits/call) | `60 req/min` (burst `15`), max `6` concurrent |
| **Pro** | `$99/mo` (`$984/yr` annual) | `2,000` MCP tool calls / 30 days (+ optional extra credits at `2` credits/call) | `180 req/min` (burst `40`), max `10` concurrent |
| **Max** | `$299/mo` (`$2,988/yr` annual) | `15,000` MCP tool calls / 30 days (+ `+20%` bonus credits on packs) | `480 req/min` (burst `100`), max `25` concurrent |

- Only successful `tools/call` responses consume your 30-day tool call quota. Protocol handshake and discovery calls (`initialize`, `ping`, `tools/list`, `resources/list`, `resources/read`) and errored tool calls do not consume tool call quota.
- Transport is stateless `POST /mcp` (`256 KiB` max request, `64 KiB` UTF-8 max response; JSON-RPC batch arrays and `GET`/`DELETE` SSE streams are not used).
- Supported `MCP-Protocol-Version` headers: `2025-03-26`, `2025-06-18`, `2025-11-25` (default), `2026-07-28`.

---

## Client Setup

### 1. Claude Code

```bash
claude mcp add --transport http alphamanifold \
  https://mcp.alphamanifold.ca/mcp \
  --header "Authorization: Bearer am_live_<your_key>"
```

Verify inside Claude Code with `/mcp` or ask:
> "Resolve Baytex Energy and show its latest 5 financial filings with documentIds."

### 2. Claude Desktop

**Option A (Recommended, Connectors UI):**
1. Open Claude Desktop **Settings -> Connectors -> Add custom connector**.
2. Enter the server URL `https://mcp.alphamanifold.ca/mcp` and configure the `Authorization` header with `Bearer am_live_<your_key>`.

**Option B (`claude_desktop_config.json` via `mcp-remote` bridge):**
For versions of Claude Desktop that only accept local `stdio` commands in `claude_desktop_config.json`, bridge to Streamable HTTP with `mcp-remote`:

```json
{
  "mcpServers": {
    "alphamanifold": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.alphamanifold.ca/mcp",
        "--header",
        "Authorization:${ALPHAMANIFOLD_AUTH_HEADER}"
      ],
      "env": {
        "ALPHAMANIFOLD_AUTH_HEADER": "Bearer am_live_<your_key>"
      }
    }
  }
}
```

### 3. Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "alphamanifold": {
      "type": "http",
      "url": "https://mcp.alphamanifold.ca/mcp",
      "headers": {
        "Authorization": "Bearer am_live_<your_key>"
      }
    }
  }
}
```

### 4. Windsurf

Add to `~/.codeium/windsurf/mcp_config.json` (or open Cascade MCP settings):

```json
{
  "mcpServers": {
    "alphamanifold": {
      "serverUrl": "https://mcp.alphamanifold.ca/mcp",
      "headers": {
        "Authorization": "Bearer ${env:ALPHAMANIFOLD_API_KEY}"
      }
    }
  }
}
```

Set `ALPHAMANIFOLD_API_KEY="am_live_<your_key>"` in your shell environment (or inline `"Bearer am_live_<your_key>"` if you prefer).

### 5. Python & Direct HTTP (`cURL`)

#### Python (`httpx`)

```python
import os
import httpx

ENDPOINT = "https://mcp.alphamanifold.ca/mcp"
HEADERS = {
    "Authorization": f"Bearer {os.environ['ALPHAMANIFOLD_API_KEY']}",
    "Content-Type": "application/json",
    "MCP-Protocol-Version": "2025-11-25",
}


def mcp_call(method: str, params: dict | None = None, req_id: int = 1) -> dict:
    payload = {"jsonrpc": "2.0", "id": req_id, "method": method}
    if params is not None:
        payload["params"] = params
    resp = httpx.post(ENDPOINT, headers=HEADERS, json=payload, timeout=30.0)
    resp.raise_for_status()
    return resp.json()


# 1. List available tools (does not consume 30-day tool quota)
tools = mcp_call("tools/list")
print([t["name"] for t in tools["result"]["tools"]])

# 2. Resolve an issuer by ticker
company = mcp_call(
    "tools/call",
    {
        "name": "resolve_company",
        "arguments": {"query": "RY", "exchange": "TSX", "asOfDate": "2025-12-31"},
    },
    req_id=2,
)
print(company["result"]["structuredContent"]["candidates"][0])

# 3. Pull a multi-period recurring table series by concept
series = mcp_call(
    "tools/call",
    {
        "name": "get_table_series",
        "arguments": {
            "ticker": "RY",
            "exchange": "TSX",
            "concept": "consolidated balance sheet",
            "maxPeriods": 4,
            "asOfDate": "2025-12-31",
        },
    },
    req_id=3,
)
print(series["result"]["content"][0]["text"][:500])
```

#### cURL

```bash
# List tools
curl -s -X POST "https://mcp.alphamanifold.ca/mcp" \
  -H "Authorization: Bearer am_live_<your_key>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'

# Call resolve_company
curl -s -X POST "https://mcp.alphamanifold.ca/mcp" \
  -H "Authorization: Bearer am_live_<your_key>" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "resolve_company",
      "arguments": {"query": "BTE", "exchange": "TSX"}
    }
  }'
```

---

## Available Tools (15 Read-Only Tools: 13 Standard + 2 Corporate)

All 15 tools accept an optional `asOfDate` parameter (`YYYY-MM-DD` inclusive through `23:59:59.999Z` UTC, or ISO-8601 UTC exclusive timestamp). Tools 1–12 are available on all plans; `get_citations` requires a paid plan (with account-free signed original-PDF verification links for enabled Corporate organizations); tools 14–15 require a Corporate workspace with full-document delivery enabled (`15` credits per uncached filing).

1. **`resolve_company`**: Resolve an active or delisted Canadian corporate issuer by current or historical ticker (`RY`, `GIB.A`), alias, English/French name, or `companyId` (reconstructed in place under `asOfDate`). Single `query` mode returns sector, industry, description snippet, 12-group `filingCountsByGroup`, per-issuer `coverage`, sparse `coverageByGroup`, and completeness `warnings`; batch `queries` mode (`1..50`) omits counts and coverage.
   - Parameters: `query?` | `queries?` (`1..50`, alias `tickers`), `exchange?` (`TSX` | `TSXV` | `CSE` | `NEO`), `limit?` (`1..10`, default `5`, single mode only), `asOfDate?`.
2. **`list_companies`**: Screen, filter, and cursor-paginate Canadian corporate issuers across TSX, TSXV, CSE, and NEO by canonical `sector`, `industry`, `exchange`, `principalJurisdiction`, `includeDelisted`, and business-description keywords (`query`), returning lightweight rows, `totalMatching`, and `facets` (`bySector`, `byExchange`, top 15 `industries`).
   - Parameters: `query?`, `sector?`, `industry?`, `exchange?`, `principalJurisdiction?`, `includeDelisted?`, `sort?` (`relevance` | `exchange_ticker` | `name_asc`), `limit?` (`1..50`, default `25`), `cursor?`, `asOfDate?`.
3. **`get_company_profile_history`**: Inspect an issuer's former EN/FR legal names, prior tickers, exchange graduations/transfers, historical jurisdictions, status changes, and corporate M&A/amalgamation/spin-off lineage with category filtering, cursor pagination, and point-in-time `asOfDate`.
   - Parameters: `companyId?` | `ticker?` (alias `symbol`), `exchange?` (with `ticker` only), `categories?` (`1..7`, alias `category`: `LEGAL_NAME` | `FRENCH_NAME` | `TICKER` | `EXCHANGE` | `JURISDICTION` | `ISSUER_STATUS` | `LINEAGE`), `asOfDate?`, `limit?` (`1..50`, default `25`), `cursor?`.
4. **`list_filings`**: List and cursor-paginate regulatory filings for one issuer (`companyId` canonical from `resolve_company`, or shortcut `ticker`), a cohort (`companyIds` / `tickers` `1..50`), or across the market. Supports incremental polling via `ingestedSince`, `hasTables`, `hasParsedText`, `sort` (`date_desc` | `date_asc`), hides NI 52-109 / fee boilerplate by default (`excludeBoilerplate: true`), and returns structured `warnings[]` plus `[CAUTION: ...]` lines when results span pre-2015 routine boundaries, unparsed/partial filings, delisted issuers, or NI 43-101 qualified-person certificates.
   - Parameters: `companyId?`, `companyIds?` (`1..50`), `ticker?`, `tickers?` (`1..50`), `exchange?`, `filingGroup?`, `filingType?`, `filingTypes?` (`1..10`), `documentType?`, `documentTypes?`, `filingNumber?`, `language?`, `bilingualDedup?`, `submittedFrom?`, `submittedTo?`, `ingestedSince?`, `hasTables?`, `hasParsedText?`, `excludeBoilerplate?`, `sort?`, `limit?` (`1..50`, default `20`), `cursor?`, `asOfDate?`.
5. **`search_filings_and_tables`**: Two modes: (1) hybrid lexical + semantic `query` search across tables, prose, and filings (English and French, optional `documentId`, or `sector`/`industry` + `groupByCompany`/`maxHitsPerCompany` `1..3` for diversified corpus screens), or (2) query-less `scope='filings'` browse with at least one filing filter. Prefer canonical `companyId` over `ticker`.
   - Parameters: `query?` (optional when `scope='filings'` + filing filter), `companyId?`, `companyIds?` (`1..50`), `ticker?`, `tickers?` (`1..50`), `documentId?`, `exchange?`, `sector?`, `industry?`, `filingGroup?`, `filingType?`, `filingTypes?`, `documentType?`, `documentTypes?`, `filingNumber?`, `language?`, `bilingualDedup?`, `year?` (`1995..2040`), `scope?` (`all` | `tables` | `prose` | `filings`), `sort?` (`relevance` | `date_desc` | `date_asc`), `submittedFrom?`, `submittedTo?`, `excludeBoilerplate?`, `suppressEntityBind?`, `excludeFlagged?`, `groupByCompany?`, `maxHitsPerCompany?` (`1..3`), `limit?` (`1..25`, default `10`), `asOfDate?`.
6. **`find_related`**: Find semantically related tables or prose across Canadian filings from a known table `annotationId` or `blockId` (provide exactly one) with required `relation` (`same_company_history` for cross-filing or cross-cadence schedules such as Technical Reports <-> AIF/MD&A or interim <-> annual notes, `cross_type_bridge` for same-issuer table <-> prose bridges, or `peers` for other issuers), optional `filingGroups` (`1..5`), and optional lexical/boolean `query`.
   - Parameters: `annotationId?` | `blockId?` (provide exactly one), `relation` (required: `same_company_history` | `cross_type_bridge` | `peers`), `query?`, `companyId?`, `companyIds?` (`1..50`), `ticker?`, `tickers?` (`1..50`), `exchange?`, `filingGroup?`, `filingGroups?` (`1..5`), `filingType?`, `filingTypes?`, `documentType?`, `documentTypes?`, `filingNumber?`, `language?`, `bilingualDedup?`, `year?`, `submittedFrom?`, `submittedTo?`, `excludeBoilerplate?`, `excludeFlagged?`, `sort?`, `limit?` (`1..25`, default `10`), `asOfDate?`.
7. **`get_filing_outline`**: Inspect filing metadata, ordered extracted table inventory (with `verificationStatus` and recurring `groupId`), figure index, and hierarchical section-heading TOC.
   - Parameters: `documentId` (required), `parentSectionRef?` (`sec:<index>`), `maxDepth?` (`1..4`), `asOfDate?`.
8. **`get_tables`**: Fetch `1..10` structured financial tables by `annotationIds` or within a `documentId`. Defaults to `format='compact'` (token-lean TSV/HTML, ~80% smaller, avoids 64 KB truncation) and `stitchMode='stitched'`; pass `format='cells'` or `'both'` for lossless `cells` grid, `verificationStatus`, `isVerified`, page confidence, and `citationUrl`.
   - Parameters: `annotationIds?`, `documentId?`, `sectionRef?`, `sectionRefs?`, `page?`, `pages?`, `pageStart?`, `pageEnd?`, `excludeFlagged?`, `rowOffset?` (`0..50000`), `maxRows?` (`1..500`, default `150`), `format?` (`compact` | `tsv` | `cells` | `both`, default `compact`), `stitchMode?` (`stitched` | `fragment`), `asOfDate?`.
9. **`get_table_series`**: Retrieve up to `20` chronological periods of a recurring statement or MD&A schedule by `annotationId`/`groupId`, discover by single issuer (`companyId` or `ticker`) + `concept`, OR fetch `1..4` recent periods across `1..10` issuers in one call via `companyIds`/`tickers` + `concept` (+ optional `filingGroup`).
   - Parameters: `annotationId?`, `groupId?`, `companyId?`, `companyIds?` (`1..10`), `ticker?`, `tickers?` (`1..10`), `exchange?`, `filingGroup?`, `concept?`, `excludeFlagged?`, `sort?` (`date_desc` | `date_asc`), `format?` (`compact` | `tsv` | `cells` | `both`; multi-issuer allows `compact` | `tsv`), `maxPeriods?` (`1..20` single default `8`; `1..4` multi default `1`), `maxRowsPerTable?` (`1..250` single default `100`; `1..100` multi default `60`), `submittedFrom?`, `submittedTo?`, `language?`, `asOfDate?`.
10. **`get_table_versions`**: Verify live against the database whether cited tables changed (`mode='check'` with `1..50` `checks` or `modifiedSince` polling) or inspect immutable revision timelines and structured cell-level diffs (`mode='history'` with `1..5` `annotationIds`).
    - Parameters: `mode` (required: `check` | `history`), `checks?` (`1..50`), `modifiedSince?`, `changeScope?` (`content` | `any`), `documentId?`, `companyId?`, `ticker?`, `limit?` (`1..50`, default `25`), `annotationIds?` (`1..5`), `includeDiffs?` (default `true`), `maxRevisions?` (`1..20`, default `10`), `asOfDate?`.
11. **`read_filing_text`**: Stream cleaned narrative prose and table footnotes by `sectionRef`, `sectionRefs` (`1..5` sections), `page`, or `pageStart`..`pageEnd` (max `20` pages and `<= 24 KB` UTF-8 per call, with `charOffset` continuation).
    - Parameters: `documentId` (required), `sectionRef?`, `sectionRefs?`, `page?`, `pageStart?`, `pageEnd?`, `charOffset?`, `includeInlineTables?` (default `true`), `asOfDate?`.
12. **`get_figure_image`**: Render a bounded JPEG crop (`<= 350 KiB`, native MCP `ImageContent` + provenance) of an embedded chart, map, diagram, or photo referenced by `figureRef` (found in `get_filing_outline` or `read_filing_text`), or pass `includeImage=false` for metadata only.
    - Parameters: `documentId` (required), `figureRef` (required, e.g. `#/pictures/0`), `maxEdgePx?` (`256..1568`, default `1024`), `includeImage?` (default `true`), `asOfDate?`.
13. **`get_citations`** *(Paid plans; signed original-PDF verification links for enabled Corporate organizations)*: Batch-generate `1..25` verifiable filing citations for pages, extracted table cells, figures, or verbatim quotes.
    - Parameters: `refs` (required, `1..25`), `locale?` (`en-CA` | `fr-CA`), `asOfDate?`.
14. **`get_filing_full_text`** *(Corporate full-document entitlement)*: Stream full extracted filing text in Markdown or plain text, optionally interleaving structured tables (`verified_preferred` | `raw_only` | `none`) or paging (`pageStart`..`pageEnd`, `maxBytes` up to `2 MiB`).
    - Parameters: `documentId` (required), `format?` (`markdown` | `plain`), `tableMode?` (`verified_preferred` | `raw_only` | `none`), `excludeFlagged?`, `pageStart?`, `pageEnd?`, `maxBytes?` (`65536..2097152`), `asOfDate?`.
15. **`get_filing_pdf`** *(Corporate full-document entitlement)*: Stream original filing PDF bytes Base64-encoded with `byteOffset` and `maxBytes` (up to `20 MiB`) support inside `POST /mcp`.
    - Parameters: `documentId` (required), `byteOffset?` (`>= 0`), `maxBytes?` (`65536..20971520`), `asOfDate?`.

## MCP Documentation Resources & Templates (`resources/read`)

- `alphamanifold://docs/table-standard`: Canonical 2D `cells` grid, `rowSpan`/`colSpan`, structural flags, and `(^n)`/`(_n)` script escapes.
- `alphamanifold://docs/filing-taxonomy`: All 12 `FilingGroup` categories, 37 `filingType` codes, Canadian exchanges, and boilerplate filters.
- `alphamanifold://docs/verification-states`: Closed 5-state `VerificationStatus` enum (`VERIFIED`, `LIKELY_CORRECT`, `CORRECTED`, `PENDING_AUTOMATED_CHECK`, `FLAGGED`), `excludeFlagged`, and `isPartialDocument`.
- `alphamanifold://docs/corpus-coverage`: Canadian exchange universe, `2015-01-01` routine vs. `1997-2007` deep-archive boundaries, parse completeness, NI 43-101 cross-type rules, and `asOfDate` caveats.
- `alphamanifold://filings/{documentId}/text` *(Corporate full-document entitlement)*: Full extracted filing text resource template (`text/markdown`).
- `alphamanifold://filings/{documentId}/pdf` *(Corporate full-document entitlement)*: Original filing PDF resource template (`application/pdf`, Base64).

---

## Example Prompts

- *"Screen TSX uranium miners with `list_companies`, search their latest AISC tables using `search_filings_and_tables(groupByCompany=true)`, and compare balance sheets across up to 10 issuers in one `get_table_series` call."*
- *"Resolve Osisko Gold Group and search its NI 43-101 technical reports for mineral resource grade tables with page citations."*
- *"Pull the last 8 quarters of Royal Bank of Canada (RY) consolidated balance sheets as of 2025-12-31 using `asOfDate`."*
- *"Find Baytex Energy's latest Q3 debt maturity note table and read the surrounding footnote text for leverage covenants."*

## Support & Legal

- Docs: [alphamanifold.ca/docs/mcp](https://alphamanifold.ca/docs/mcp)
- Privacy Policy: [alphamanifold.ca/privacy](https://alphamanifold.ca/privacy)
- Terms of Service: [alphamanifold.ca/terms](https://alphamanifold.ca/terms)
- Contact: `support@alphamanifold.ca`
