---
name: grafana-metrics
description: "Query live metrics from the Grafana MCP server (Prometheus/Mimir) and return a strict report: the requested metric values, the exact PromQL queries used, and prefilled Grafana Explore links. Use when the user asks for metrics, monitoring data, time-series values, rates, error/latency/uptime/resource usage, or any numbers that should come from Grafana, Prometheus, or Mimir."
license: MIT
compatibility: opencode
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: observability
  triggers: metrics, Grafana, Prometheus, Mimir, PromQL, monitoring, time series, rate, latency, error rate, uptime, CPU, memory, disk, network, dashboard
  role: query
  scope: read
  output-format: report
  related-skills: monitoring-expert
---

# Grafana Metrics

Answer metrics questions from the live Grafana instance via the `grafana` MCP server — never from memory.

## Instance Reference

Verified facts about this deployment:

- **User-facing Grafana base URL:** `http://grafana.thetomie.com:3000` — HTTP, port `3000`, **not** HTTPS.
- **MCP endpoint:** `https://mcp-grafana.thetomie.com/mcp` — remote Streamable HTTP, Basic auth, Viewer-scoped service account `sa-1-k8s-grafana-mcp` (not admin).
- **Org:** `currentOrgId: 1`.
- **Read-only:** write tools are exposed by the MCP server but refused by Grafana for this account. Never attempt them.

Current datasources (as returned by `list_datasources`):

| UID | Name | Type | Default | Notes |
|---|---|---|---|---|
| `mimir` | Mimir | `prometheus` | yes | Prometheus-compatible; `get_datasource` shows `url: http://mimir-gateway.mimir.svc:80/prometheus`, `jsonData.timeInterval: "30s"`, `X-Scope-OrgID` header |
| `cloudflare` | Cloudflare | `yesoreyeram-infinity-datasource` | no | Not Prometheus; not for PromQL metrics |

- **No Loki datasource exists** (`query_loki_logs` returns no data). Do not use Loki unless `list_datasources` shows a Loki datasource.
- **Always call `list_datasources` first** — treat the table above as current defaults only and resolve datasource UIDs dynamically.

Only the `explorer` and `researcher` agents are allowed to call `grafana_*` tools in this repo; orchestrator, coder, tester, reviewer, and gitops are denied them. Agents without `grafana_*` access must delegate to `explorer` or `researcher` (via subagent) with the exact request and query plan, require the same report format, and never fabricate results or bypass with shell/web.

## Core Workflow

1. **Parse the request** — Extract each requested metric/key figure, any label filters or grouping, and the time range. Default to `now-1h` → `now` when unspecified and state it as an assumption. Ask a clarifying question only if the target/metric is truly ambiguous; otherwise proceed with sensible defaults.
2. **Resolve the datasource** — Call `list_datasources` (filters: `limit`, `offset`, `type`, `name`; returns `{datasources:[{id,uid,name,type,isDefault}], total, hasMore}`). Pick the default `prometheus`-type datasource (`mimir` today). Use `get_datasource` with `uid` or `name` if details are needed.
3. **Discover metric and label names before writing PromQL when uncertain**:
   - `list_prometheus_metric_names` — `datasourceUid`, optional `regex`, `limit` (default 10), `page`.
   - `list_prometheus_label_names` — `datasourceUid`, optional `matches` (array of selectors, e.g. `["{job=\"api\"}"]` or `[{"filters":[{"name":"job","value":"api","type":"="}]}]`), `startRfc3339`, `endRfc3339`, `limit`.
   - `list_prometheus_label_values` — same arguments plus required `labelName`.
   - If the user references a dashboard or asks for "the query behind X", use `search_dashboards` and `get_dashboard_panel_queries` (`uid`, optional `panelId`) to reuse its query.
4. **Query Prometheus** — Use `query_prometheus`:
   - required `datasourceUid`, `expr`;
   - optional `queryType` (`range` default | `instant`), `startTime`, `endTime` (RFC3339 or relative like `now-1h`, `now`);
   - for `range`: **`startTime` and `stepSeconds` are required** — omitting `startTime` errors (no default); `endTime` defaults to `now`; step e.g. `60` for ≤1h, `300` for ≤6h, `900` or `3600` for longer;
   - for `instant`: `startTime` is optional (defaults to `endTime`/`now`) and `stepSeconds` is not used;
   - use `queryType: "instant"` for current values;
   - returns JSON text including `data` (Prometheus matrix/vector), optional `hints`/`warnings`, and a best-effort `exploreUrl` when the tool can resolve the public URL (absent otherwise — always fall back to `generate_deeplink`).
   - Use `query_prometheus_histogram` for percentiles: `datasourceUid`, `metric`, `percentile`, `labels`, `rateInterval` (default `5m`), `startTime`, `endTime`, `stepSeconds`; returns `{result, query, hints?}`.
   - PromQL idioms: `rate()`/`increase()` for counters, label matchers taken from context or discovery, no invented label values.
5. **Validate** — On empty results, relax/verify selectors (metric name, labels, time range) and retry once before reporting `No data`. Capture `hints`, `warnings`, and any truncation metadata for the report.
6. **Build Explore links** — Prefer the `exploreUrl` field from the tool response; otherwise call `generate_deeplink`; only as a last resort hand-build the `panes` URL. See `## Explore Links`.
7. **Format the response** — Follow `## Return Format` exactly: section order, headings, table columns, query entries, Explore links, warnings.
8. **Delegation** — Agents without `grafana_*` permission must delegate to `explorer`/`researcher` (via subagent), supplying the exact request and query plan and demanding this same report format. Never fabricate or bypass with shell/web.

## Explore Links

Produce links in this order:

1. **`exploreUrl`** returned best-effort by `query_prometheus` when the tool can resolve the public URL; absent otherwise, so always fall back to `generate_deeplink` if it is missing.
2. **`generate_deeplink`** — call with `resourceType: "explore"`, `datasourceUid`, `queries` (array, e.g. `[{"refId":"A","expr":"up","instant":true}]`; set `"instant": true` or `"range": true` on each query object to preserve instant vs range semantics), `timeRange: {from, to}`. It returns the exact Explore URL.
3. **Fallback template (last resort)** — only if both above failed. Build:

```text
<base>/explore?panes=<URL-encoded JSON>&schemaVersion=1
```

Where `<base>` is `http://grafana.thetomie.com:3000` and the pane JSON is:

```json
{"a":{"datasource":"<uid>","queries":[{"refId":"A","expr":"<PromQL>","datasource":{"uid":"<uid>"}}],"range":{"from":"now-1h","to":"now"}}}
```

- URL-encode the pane JSON with `encodeURIComponent(JSON.stringify(panes))`.
- The current format is `<base>/explore?panes=<URL-encoded JSON>&schemaVersion=1`; multiple queries go in the pane's `queries` array with distinct `refId`s (`A`, `B`, ...).
- Prefer relative ranges (`now-1h`, `now`) in `range.from`/`range.to`, or epoch-millisecond strings for absolute times, because Grafana's parsing of ISO formats is strict. Put the time range inside the pane `range`, not at the top level.
- The old bare `?orgId=1&datasource=...&expr=...` query params are **not** a supported prefill format for Grafana v10–v12. Do not use them.
- Never fabricate or truncate a URL. A verified `generate_deeplink` result for `up` on `mimir` over `now-1h`→`now` is:

```text
http://grafana.thetomie.com:3000/explore?panes=%7B%22a%22%3A%7B%22datasource%22%3A%22mimir%22%2C%22queries%22%3A%5B%7B%22datasource%22%3A%7B%22uid%22%3A%22mimir%22%7D%2C%22expr%22%3A%22up%22%2C%22refId%22%3A%22A%22%7D%5D%2C%22range%22%3A%7B%22from%22%3A%22now-1h%22%2C%22to%22%3A%22now%22%7D%7D%7D&schemaVersion=1
```

## Return Format

This format is mandatory. Use exactly this section order and these headings; add no extra top-level sections.

````markdown
## Metrics
<one-sentence direct answer to the user's question>

| Metric | Value | Unit | Time range | Notes |
|---|---|---|---|---|
| <metric the user asked for> | <value or "No data"> | <unit> | <from → to> | <labels/aggregation/refId/assumptions> |

### Queries
- **A** — `<datasource uid>` — `<instant|range>`[, step `<N>s` for range], `<from → to>`:
  ```promql
  <exact PromQL sent to the MCP>
  ```

### Explore
- [<metric label>](<url from exploreUrl / generate_deeplink>)

### Warnings
- <assumptions, empty results, truncation, missing datasource; or "None">
````

Strict rules:

- Every metric the user asked for MUST have its own table row, in the order requested. If it could not be retrieved, the row value is `No data` and the reason goes in `### Warnings`. Never silently drop a requested metric.
- Never fabricate values, metric names, label values, datasource UIDs, or URLs. All numbers must come from actual tool output.
- Table `Value` is the scalar that answers the ask: latest value for instant/current; for range use the requested aggregate (avg/max/min) or the latest value and say which in `Notes`. `Notes` carries labels, aggregation, refId, and assumptions. `Unit` must be filled (e.g. `%`, `cores`, `bytes/s`, `req/s`, `ms`, `count`).
- `Time range` shows the actual window used (relative and/or concrete timestamps).
- Every executed query appears verbatim under `### Queries`, one bullet per query with a distinct refId (A, B, C…), datasource UID, query type, step (for range), and time range. Never list a query you did not run.
- For `query_prometheus_histogram`, report the `query` field returned by the tool — the generated PromQL — verbatim under `### Queries`, not the bare metric name.
- Every query gets a prefilled Explore link under `### Explore`. If link generation failed, write `Explore link unavailable (<reason>)` in `### Warnings` and still show the query.
- Multiple series: add one row per series when a breakdown was requested (labels in `Notes`), otherwise aggregate and note the aggregation.
- No data / permission / datasource errors: report the exact error text in `### Warnings` and put `No data` in the table; never fall back to shell, web search, or invented numbers.

## Example

> Illustrative report only. The values below are **placeholders**, not live data; the Explore URL is the verified link shape returned by `generate_deeplink` for `up` on `mimir`.

<!-- illustrative values -->
````markdown
## Metrics
All scrape targets are reporting up over the last hour.

| Metric | Value | Unit | Time range | Notes |
|---|---|---|---|---|
| `up` | 1 | up (0/1) | now-1h → now | refId A; latest sample; no label filter applied; illustrative value |

### Queries
- **A** — `mimir` — `range`, step `60s`, `now-1h → now`:
  ```promql
  up
  ```

### Explore
- [`up`](http://grafana.thetomie.com:3000/explore?panes=%7B%22a%22%3A%7B%22datasource%22%3A%22mimir%22%2C%22queries%22%3A%5B%7B%22datasource%22%3A%7B%22uid%22%3A%22mimir%22%7D%2C%22expr%22%3A%22up%22%2C%22refId%22%3A%22A%22%7D%5D%2C%22range%22%3A%7B%22from%22%3A%22now-1h%22%2C%22to%22%3A%22now%22%7D%7D%7D&schemaVersion=1)

### Warnings
- Assumed time range `now-1h → now` because none was specified.
````

## Constraints

### MUST DO

- Call `list_datasources` first on every metrics request and resolve datasource UIDs dynamically; prefer the default `prometheus`-type datasource.
- Use `grafana_*` MCP tools only (for example `query_prometheus`, `query_prometheus_histogram`, `generate_deeplink`, `search_dashboards`); never query Prometheus/Mimir over HTTP, shell, or web.
- Report the exact PromQL, datasource UID, query type, step, and time range for every query actually run.
- Include tool-generated Explore links (prefer `exploreUrl`, else `generate_deeplink`, else the documented fallback).
- State assumptions explicitly, default to `now-1h` → `now`, and report `No data` when results are empty after one retry.
- Delegate to `explorer`/`researcher` if you lack `grafana_*` permission, supplying the request/query plan and requiring this report format.

### MUST NOT DO

- Never call write or mutating tools (`update_dashboard`, `create_folder`, annotations/alert writes, `grafana_api_request`, etc.) — the token is Viewer-scoped and write tools are refused.
- Never invent data, metric names, label values, datasource UIDs, or URLs; never fabricate or truncate an Explore link.
- Never silently drop a requested metric; every requested metric gets a table row.
- Never use Loki unless `list_datasources` shows a Loki datasource; otherwise `query_loki_logs` has no data.
- Never use the unsupported bare `?orgId=1&datasource=...&expr=...` Explore prefill params for v10–v12.
- Never leak Basic-auth credentials, tokens, or Authorization headers.
- Never present illustrative example values as real metrics.
- Never bypass denied tools via shell, web search, or another service.
