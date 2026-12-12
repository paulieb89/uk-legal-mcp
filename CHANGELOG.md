# Changelog

All notable changes to `uk-legal-mcp` are documented here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/). Version numbers follow semver.

## [0.11.3] — 2026-12-12

### Changed

- Each release now publishes `server.json` to the official MCP Registry after the PyPI publish and Fly deploy, so the registry listing (previously stuck at 0.6.1) tracks the shipped version (#124). No change to the server itself.

## [0.11.2] — 2026-11-19

### Fixed

- Tools that return Find Case Law content (`case_law_search`, `case_law_grep_judgment`, `judgment_get_header`, `judgment_get_index`, `judgment_get_paragraph`, `citations_network`) now carry the attribution the Open Justice Licence v2.0 requires: "Contains information licensed under the Open Justice - Licence v2.0.", with a link to the licence.

## [0.11.1] — 2026-11-19

### Fixed

- `hmrc_check_mtd_status` is no longer offered on the hosted instance, which has only HMRC sandbox credentials and so returned HMRC test data. A self-hosted instance with `HMRC_API_BASE=https://api.service.hmrc.gov.uk` still offers it.
- HMRC responses are cached for 24 hours instead of 90 days (#110).
- `server://about` replaces "no user query or response data is stored" with an accurate `data_handling` statement: query content is not logged, and responses may be cached for up to 24 hours. The figure is derived from the configured caches.

## [0.11.0] — 2026-11-18

### Breaking

- `citations_format_oscola` verifies the citation itself and raises `not_found` / `validation` instead of returning a status result. The `confidence` argument is no longer used.
- `citations_resolve` adds `verified` and `search_url`; for Acts, `resolved_url` is null and the search link is in `search_url`.

### Fixed

- SIs are verified against legislation.gov.uk; a citation the source confirms absent scores 0.0.
- Rate limits and server errors from TNA or legislation.gov.uk raise a transient error instead of marking a document absent.
- `judgment_get_paragraph` returns `not_found` naming a missing eId; unhandled tool errors are now classified (#105).
- `legislation_get_section` and `legislation_get_toc` reject unknown type codes.

### Added

- `/health` reports `version` and `git_sha`.

## [0.10.0] — 2026-11-15

### Changed

- **Python 3.11 or later is now required** (3.10 reached end of life in October 2026).
- **Metrics now come from the shared `mcpfleet-obs` package** instead of a local copy. Metric names are unchanged, and `uk_legal_tool_calls_total` gains a `source` label (`tool` or `middleware`) so calls rejected by input validation can be told apart from tool failures. Calls to tool names that do not exist are now labelled `tool="_unknown_"` (previously `"unknown"`), and the latency histogram uses the same label instead of one series per made-up name.

## [0.9.2] — 2026-11-13

### Added

- **`error_category` label on `uk_legal_tool_calls_total`** — failed calls now carry the category from the error (`transient`, `validation`, `not_found`, `auth_required`, `configuration`, `unknown`); successful calls leave it empty. Queries that match the full label set need to sum over it.

### Fixed

- **`citations_format_oscola` put the division before the number** — `[2026] EWHC 2320 (Ch)` came out as `[2026] EWHC (Ch) 2320`, and divisions were title-cased (`(Kb)`, `(Grc)`). Output now follows The National Archives' form, e.g. `(Ch)`, `(KB)`, `(GRC)`. Thanks to ATM-guess (#79). The QB, Admlty and BP divisions are still missing from the court tables (#99).

## [0.9.1] — 2026-11-04

Hardening follow-ups to 0.9.0. No tool names, schemas or legal-research behaviour changed.

### Changed

- **Response caches are bounded** — every response cache used an in-memory store with no entry limit, so a long-running process kept growing towards its memory budget. Caches now keep at most `CACHE_MAX_ENTRIES` entries per collection (default 300; the least recently used are evicted first) and do not cache any single response over 256 KB. Typical tool-call responses are about 12 KB.
- **Metric labels are bounded** — the `tool` label is the registered tool name, or `unknown` for a name that is not a tool (probe traffic had created series for made-up names), and `client_name` keeps the first `CLIENT_LABEL_MAX` (default 40) distinct client names before folding the rest into `other`. The exact client name is still written to the `client_connected` log line.
- **The latency histogram now reaches 60 s** — it stopped at 10 s, which hid how slow the slowest calls were. `uk_legal_tool_duration_seconds` gains 30 s and 60 s buckets.

### Fixed

- **A blocked legislation.gov.uk request fails in about 1 s instead of 7 s** — a `202` with an empty body is the site's WAF silently blocking the request, not a document still rendering. The client now retries once after 1 s and then returns the existing retryable upstream-block error. A `202` that carries a body is a real render in progress and still polls for up to 7 s.

- **Client connections are attributed to the right client again** — since 0.9.0 (FastMCP 4, MCP SDK 2.x) every `initialize` client was logged and counted as `unknown`, because the SDK renamed `clientInfo` to `client_info`, and clients that open with the sessionless `server/discover` handshake were not counted at all. Both handshakes are now read and counted, in the `client_connected` log line and in `uk_legal_client_connections_total`.

### Added

- **`uk_legal_upstream_blocks_total{upstream,kind}`** — counts requests legislation.gov.uk answered with a WAF challenge page, an empty body, or an empty `202`, so a recurrence is visible in metrics instead of looking like random tool errors.

## [0.9.0] — 2026-11-04

Upgrades the server to FastMCP 4 and fixes legislation.gov.uk fetches from the production IP. The tool, prompt, resource and route surface is unchanged: a parity test compares it against a FastMCP 3 baseline (37 tools, 4 prompts, 1 resource, 8 templates).

### Changed

- **FastMCP 3.2.3 → 4.1.3** — FastMCP 4 starts each mounted server's lifespan separately, so every module now inherits the gateway-owned HTTP client context instead of opening a second pool. Two `parliament_*` tool docstrings moved to explicit `description=` arguments. `ErrorHandlingMiddleware` is configured with `transform_errors=False`. `GET /mcp` and `DELETE /mcp` still return the native 405.

### Fixed

- **Legislation tools no longer fail from the production IP** — the legislation client impersonated Chrome, which legislation.gov.uk's fair use policy does not allow for non-browser clients. From the production Fly IP that drew a silent `202` with an empty body, which the client polled for about 7 s before failing, so most uncached `legislation_get_section` calls errored or ran into the 10 s histogram cap. The client now sends an identifying `User-Agent` and no longer impersonates a browser. Probed from the production machine with the same IP and URLs, identified clients succeeded 3 of 3 and Chrome impersonation 0 of 3. A nonexistent section now returns a non-retryable `not_found` instead of a retryable upstream block.
- **The `User-Agent` carries the real package version** — it was hardcoded at `0.3`. The version is declared once (`PROJECT_VERSION` in `deps.py`) and the gateway reuses it.

### Added

- **Version consistency checks** — `scripts/check_version_sync.py` asserts `pyproject.toml`, `[tool.bumpversion]` and both `server.json` entries agree. It runs in CI, and in the release workflow with `--expect <tag>`, so a release cut from the wrong version cannot publish. `scripts/check-deploy-drift.sh` reports whether production, PyPI and the latest tag agree.

## [0.8.6] — 2026-10-27

### Removed

- **Synthetic legacy `GET /mcp` stream** — the held-open `200 text/event-stream` shim, its eviction, TTL and ping machinery, the `GET_STREAM_MODE` setting, the stream admission and eviction metrics, and `open_streams` on `/health` are removed. `GET /mcp` now returns the native 405. Interoperability runs on staging (claude.ai web, ChatGPT web, Claude Code, Codex) completed their handshake, tool discovery and tool calls with a native 405, and none needed the synthetic stream. The `Accept` normaliser is unchanged.

## [0.8.5] — 2026-10-26

This release also includes the 0.8.3 and 0.8.4 changes, which were merged but never published on their own.

Source-integrity fix for Hansard column lookup.

### Fixed

- **`parliament_lookup_by_column` no longer returns false zero matches** — with `house` omitted (the default), upstream answers no results even for a Lords citation, so a valid Lords citation such as HL Deb vol 849 col 200 reported zero matches. The default now searches the Commons and Lords separately and reports zero only when both are valid and empty.
- **Incomplete column results are reported** — matches that cannot be parsed are counted in a new `unparsed_results` field, so `total_results` is no longer silently larger than the returned `matches`.
- **Malformed case-law responses are errors, not empty results** — an unreadable XML body, a non-Atom body (including an HTML page returned with HTTP 200), or a page where no entry can be parsed is a retryable `transient` error. Individual unparseable entries are omitted and counted in a new `unparsed_results` field.
- **Failure in either House fails the whole lookup** — a default search never returns a single-House result as if it were complete.
- **Malformed or unparseable column responses are errors** — a page without `Results` or a valid `TotalResultCount` is replayed once, then returned as a retryable `transient` error. So is a page whose reported matches cannot be parsed.

## [0.8.4] — 2026-10-26

Response integrity fixes. No tool names, schemas or legal-research behaviour changed.

### Fixed

- **Hansard contributions with no valid result fields are an error, not an empty search** — a contributions page without a `Results` list and a valid `TotalResultCount` is replayed once, then returned as a retryable `transient` error. A valid zero-result page still returns an empty successful search.
- **Hansard search reports a partial envelope as degraded** — the `/search.json` aggregate totals are checked. A response missing or invalid totals now returns `enrichment_status: "degraded"` with a `malformed` upstream warning, and the successful contribution results are kept. Absent or invalid totals are reported as null, never zero.
- **Case-law pagination comes from the feed's links** — `has_more` is true when the feed has a `next` link (or more entries than `limit`). `total_pages` is read from the page number of the `last` link, and is null when that link is absent. Absent counts are no longer defaulted to zero.
- **Case-law `page` reflects the requested page** — it was previously derived from an OpenSearch `startIndex` the feed does not supply, so page 2 reported page 1.

## [0.8.3] — 2026-10-26

Observability only. Admission policy is unchanged.

### Added

- **Client family on held GET `/mcp` streams** — each stream is tagged with a fixed family (`chatgpt`, `claude`, `codex`, `unknown`) derived from its User-Agent. The raw header is not stored or logged.
- **Eviction logs and metric by family** — each eviction logs the evicted and admitting families and the evicted stream's age, and increments `uk_legal_stream_evictions_by_family_total{evicted_family, admitting_family, region}`.
- **Eviction age** — `uk_legal_stream_eviction_age_seconds{evicted_family, admitting_family, region}` histogram of how long an evicted stream had been open.
- **Incoming GET rate** — `uk_legal_stream_admissions_total{family, region}` counts every held stream admitted, so incoming volume can be told apart from churn.

## [0.8.2] — 2026-10-26

Committee search correctness and stream observability.

### Fixed

- **`committees_search_committees` finds committees at small limits** — the name query was applied to the first `limit` committees returned upstream, so a match beyond that window was silently dropped (for example, "Public Accounts" at `limit=5` returned nothing). The query is now sent to the Committees API as `SearchTerm`, so `limit` applies after the search.

### Added

- **Eviction visibility for held-open GET `/mcp` streams** — each eviction logs the evicted stream id and cap, and increments `uk_legal_stream_evictions_total` on `/metrics`.

## [0.8.1] — 2026-10-26

Containment release for the legacy GET `/mcp` stream.

### Fixed

- **Bounded legacy GET `/mcp` streams** — held-open GET streams are capped at 20 per instance, expire after 5 minutes, send 25-second keep-alive pings and a retry hint, and evict the oldest stream at capacity. `/health` reports `open_streams`. `GET_STREAM_MODE=405` restores the previous 405 behaviour. DELETE still returns 405.
- **Fly concurrency** — production and staging use soft 25 / hard 50 request limits, leaving headroom for POST traffic beside the held GET streams.

### Added

- Staging app config (`fly.staging.toml`) and a staging deploy workflow, plus a deployed/local `citations_parse` smoke test (`scripts/mcp_smoke_test.py`).

## [0.8.0] — 2026-10-23

### Added

- **Source-faithful HMRC and committee retrieval** — adds bounded official HMRC internal-manual reading, plus committee-business discovery and exact inquiry filtering with preserved evidence provenance.

### Changed

- **More resilient legal-source retrieval** — Hansard returns authoritative contributions when optional enrichment is unavailable; legislation search discloses a same-source full-text fallback after a classified WAF failure; and `read_resource` now explains that server resource URIs are not ordinary web URLs.

## [0.7.1] — 2026-09-14

Paging and matching fixes across votes, committees, bills and HMRC.

### Fixed

- **`hmrc_get_vat_rate` matching is exact, not phrase-containment** — a qualified query like `pet food` no longer resolves via the broader `food` category. Extra words are never discarded, since a qualifier can change VAT treatment (pet food, over-the-counter medicine, animal cremation). Exempt entries now report `rate_percentage=None` rather than `0.0` — exemption is not a 0% taxable rate. Adds previously-missing categories (pet food, qualifying dispensed prescriptions, burial/cremation of the dead) with their own verified GOV.UK sourcing.
- **`votes_search_divisions` paging is source-faithful** — Lords search now uses the Lords API's own `limit`/`offset` parameter names; Commons requests respect the API's 25-row cap; `offset` is no longer capped at 2000, so every result of a large query is reachable. `total` is the API's full match count, `returned` is the page length, `has_more` is `offset + returned < total`.
- **`committees_search_evidence` `evidence_type="both"` paging is complete** — now all oral evidence followed by all written evidence, so continuing at `offset + returned` visits every item once. Adds `total`; `offset` is no longer capped at 2000.
- **`bills_search_bills` filters by originating house correctly** — `house` now sends the Bills API's `OriginatingHouse` filter, as documented, instead of `CurrentHouse`. Adds `originating_house` to results so the filter can be checked.
- **`bills_search_bills` paging is fully reachable** — `offset` is no longer capped at 2000; it is bounded only by the Bills API's int32 `Skip`.

## [0.7.0] — 2026-09-13

Source-fidelity fixes. Several output fields are now nullable where the
upstream source does not establish a value, hence the minor version.

### Fixed

- **`hmrc_get_vat_rate` no longer fabricates rates** — unmatched or ambiguous queries return null `rate` / `rate_percentage` / `matched_category` instead of a guessed 20%; matching is whole-phrase and most-specific (`hot food` is standard-rated, not zero). Adds `matched_category`, `verified_on` and `source_url`; `effective_from` is only set where evidenced.
- **Legislation provisions resolve exactly** — `legislation_get_section` returns the requested section/regulation/article's own heading and text, with no document preamble or enclosing Part title; unknown provisions return `not_found`.
- **Parliament attribution is source-faithful** — `member_name` comes only from Hansard's `MemberName` (null on the debate-contributions path, which has no such field); `party` is no longer inferred from `AttributedTo` and `party_breakdown` is empty.
- **`parliament_find_member` handles null membership status** — no longer crashes on ended memberships; `is_current` is true/false/null from the source.
- **`committees_search_evidence` handles organisation witnesses** — rendered as `Organisation (Role)` instead of raising a validation error.
- **`bills_get_bill` populates `royal_assent_date`** — only for enacted bills whose current stage is Royal Assent.

### Changed

- Release pipeline runs the non-live suite, verifies the built wheel and image, and publishes those exact artifacts.

## [0.6.1] — 2026-09-04

Prepared 2026-06-29 but never released — no tag was cut, so PyPI and the MCP
registry never received it and the 29 June production deploy went out by hand
as 0.6.0. This release ships the June work together with everything that
landed since.

### Fixed

- **curl_cffi HTTP failures were classified as `unknown` / non-retryable** — `raise_http_tool_error` type-checked only `httpx` exceptions, but the legislation client is curl_cffi (Chrome impersonation, required to pass CloudFront). `curl_cffi.requests.exceptions.HTTPError` shares no ancestor with `httpx.HTTPStatusError`, so every legislation HTTP error fell through to the generic catch-all with `is_retryable=False` and the status code was never read — making the existing 429/503 → transient mapping unreachable for all three `legislation_*` tools. Observed live: three consecutive calls returned `{"error_category": "unknown", "is_retryable": false}` for an upstream 438 that cleared itself within a minute. Status classification is now shared by both client families, and unrecognised 4xx/5xx are treated as transient and retryable rather than terminal.

- **FastMCP pinned back to 3.2.3** — 3.2.4 introduced a breaking change that wraps single-Pydantic-model tool parameters in a `params` envelope, causing all 8 modules to fail with `Missing required argument` / `Unexpected keyword argument` errors on every tool call. 3.2.3 generates flat schemas as expected by MCP clients.
- **LEGISLATION regex: lowercase connector words** — Act titles containing lowercase connectors (e.g. "Landlord and Tenant Act 1985", "Town and Country Planning Act 1990") were not matched because the pattern required every word to start with a capital letter. Fixed to allow lowercase inner words.
- **NEUTRAL regex: trailing division qualifier** — Citations of the form `[2026] EWHC 1446 (Ch)` were parsed as bare ambiguous `EWHC` (confidence 0.5, no URL) instead of resolving to `EWHC (Ch)` (confidence 1.0, canonical TNA URL). Added an optional capture group for the trailing `(Division)` and wired it through `_parse_citation_from_match` to qualify the court code before ambiguity checks and URL resolution.
- **`.dockerignore` nested cache globs** — Added `**/.mypy_cache/` and `**/.pytest_cache/` patterns to exclude nested per-module cache directories from the Docker build context.

### Tests

- 15 tests added for error classification (`tests/test_error_classification.py`), asserting both client families classify identically and that `unknown` is unreachable when a status code exists.
- 9 regression tests added covering both citation bugs: 4 for legislation lowercase connectors, 5 for EWHC trailing division qualifiers (including bare-EWHC still-ambiguous case). Suite: 51 tests, all passing.

### Changed

- **`websiteUrl` now points at the current product page** — `server.json` pointed at `/products/legal-research`, a pre-relaunch skill page that 308s to `/products/uk-legal-mcp`. The registry propagates this field to Glama, PulseMCP and other aggregators, and the registry entry has carried the stale URL since 0.4.0.
- **`serverInfo.websiteUrl` aligned with `server.json`** — it pointed at the GitHub repo, so a connecting client and a user arriving from a registry listing were sent to different places.
- **`.claude/rules/gateway.md` corrected** — it documented `/.well-known/mcp.json` and `/.well-known/agent.json`; neither exists. The real routes are `/.well-known/mcp/server-card.json` and `/.well-known/glama.json`.
- **`uv.lock` regenerated** — it disagreed with `pyproject.toml` on both the package version and the fastmcp pin, and failed `uv lock --check`. A `uv sync --locked` build would have failed outright.
- **Removed the Fly.io per-PR preview workflow** — it had failed on every PR since May (`unauthorized` at app-creation time, a deploy-scoped token cannot create apps).

## [0.6.0] — 2026-06-15

### Added

- **`citations_format_oscola` tool** — converts a resolved citation (output of `citations_resolve`) into a correctly-formatted OSCOLA 4th edition citation string. Handles neutral citations, law reports (with/without volume), legislation section references, and SIs. Refuses if `confidence == 0.0` or a neutral citation has no `resolved_url`. Offline/regex only; `openWorldHint=False`.
- **`limit` parameter on `case_law_search`** — default 10, max 50. Prevents context blow-up on broad searches and lets callers tune depth.
- **Limit parameters on `legislation_search` and HMRC module** — matching the case_law pattern.
- **Gateway integration test suite** (`tests/test_gateway.py`) — in-process FastMCP client tests covering server identity, tool listing, schema validity, companion tool registration, resource templates, offline citation execution, and custom HTTP routes (`/health`, `/metrics`, `/.well-known/*`). No live API calls.

### Changed

- **FastMCP v3 inline `Annotated` params** — all tool inputs migrated from Pydantic `BaseModel` to `Annotated[T, Field(...)]` inline parameters, matching the FastMCP v3 canonical pattern.

### Fixed

- **`ctx` keyword-only pattern** — 7 tool functions across `bills`, `committees`, and `votes` were using `ctx: Context = None` default; corrected to `*, ctx: Context` keyword-only injection.
- **`citations_resolve` `openWorldHint`** — was `False`; corrected to `True` (the tool performs a live HTTP HEAD request against TNA to verify judgment existence).
- **Six field-mapping bugs in parliament module** — found by live wire-probing; fixes include Hansard `Overview.Source` enum, debate `ContentHtml` mapping, division ID cross-resolution, member API field names, and petition date fields.
- **Fake neutral citation detection** — `citations_resolve` HEAD check now returns `confidence=0.0` for citations that parse correctly but resolve to a 404, preventing fabricated neutral citations from slipping through as verified.
- **Welsh Atom title span wrapper** — `legislation_search` recursive findall for span elements under a div wrapper in Welsh-language Atom entries.
- **Regnal year IDs in `legislation_search`** — corrected ID extraction for Acts using regnal-year identifiers (e.g. `ukpga/Geo6/...`).

### Chore

- Removed `TODO.md` and `AGENTS.md` from the repository (contained personal session notes and account details not suitable for a public repo).
- Updated `.gitignore` to cover eval artefacts, `.claude/`, and internal doc trees.
- CI release actions bumped to Node 24.

## [0.5.1] — 2026-05-30

Patch on top of 0.5.0. No new tools, no API changes. Two findings from an external review + four backlog items. Verified on a throwaway staging deploy (since destroyed) via ChatGPT dogfeed and via Claude Code as a native client.

### Changed

- **AI-disclosure accuracy (citations).** `citations_parse`'s `disambiguate` now defaults to **`False`** (was `True`) — parsing is pure regex unless the caller opts in. When `True`, ambiguous citations (e.g. bare `EWHC` without a division) are sent to the **connected client's own model** via MCP sampling — the server still runs no LLM of its own. `server://about` renames `no_llm_in_loop` → `llm_posture` with precise wording, and the citations upstream entry now reads `"none (regex; optional client-side LLM disambiguation, off by default)"`. Closes the disclosure gap where the server advertised "no LLM / responses direct from APIs" while a default-on path routed through a client model.
- **`case_law_search` description** — adds a nudge to narrow by court + year filters before grep-iterating across full judgments (Smith v HMRC dogfeed dropped from 13 → 7 calls).
- **`bills_search_bills` `session` field** — description now states it is a numeric session ID (e.g. `40` = 2024-25), NOT a year string; omit and filter if only the year is known.
- **Resource-URI mentions name a tool companion** — `parliament_search_hansard`, `parliament_lookup_by_column`, `legislation_get_section`, `legislation_get_toc`, and the parliament prompts now pair every `hansard://` / `legislation://` URI with an explicit `read_resource(uri=...)` / named-companion-tool form, so tool-only clients (ChatGPT) have an executable path. All descriptions remain within the 150-word cap.

### Added

- **Bridge-tool annotation parity** — the auto-generated `ResourcesAsTools`/`PromptsAsTools` bridge tools (`list_resources`, `read_resource`, `list_prompts`, `get_prompt`) now carry the full `readOnlyHint`/`destructiveHint`/`idempotentHint`/`openWorldHint` quartet (previously partial/absent), via a small custom `Transform.list_tools` in `gateway.py`. Confirmed on the ChatGPT wire (every bridge call shows READ + OPEN WORLD).

### Verified / investigated

- **`list_resources` empty on ChatGPT (backlog v1.2-11) — diagnosed, kept.** Server is healthy (emits the full 3635-char catalog, `200 OK`, `status=ok`); ChatGPT receives ~1 token because its MCP client cannot consume `ResourcesAsTools`' double-encoded `{result:"<json>"}` shape. **Claude Code (native+tool client) consumes the identical output perfectly** and relies on the bridge as the only surface that discovers the 8 resource templates (native `resources/list` returns static resources only). **Decision: keep the bridges** — they are load-bearing for native-tool clients (Claude Code, Codex); ChatGPT's limitation is non-blocking (it succeeds via the named twin tools). Optional additive follow-up (0.6.0): a clean named catalog tool for ChatGPT discovery.
- **Staging dogfeed (ChatGPT, 5 unprimed prompts, 2026-05-30):** Miller OSCOLA, Lord Hope / Hereditary Peers Bill (6 contributions), Smith v HMRC (`[2026] UKFTT 00663 (TC)`), Pet Abduction, Online Safety Act both-sides — all produced correct, cited, honestly-hedged answers. `/metrics` showed every domain tool `status=ok`, zero errors.

## [0.5.0] — 2026-05-30

Released to production at `uk-legal-mcp.fly.dev` on 2026-05-30.

### Added

- **XML safety adapter** (`src/xml_safe.py`) — pure-lxml hardened `parse_xml()` with two-layer defence: regex pre-parse rejecting `<!DOCTYPE`/`<!ENTITY`/`SYSTEM`/`PUBLIC` plus an `XMLParser` configured `resolve_entities=False, no_network=True, load_dtd=False, huge_tree=False`. Replaces deprecated-upstream `defusedxml`. All XML callsites in `case_law`, `legislation`, `parliament` route through it. 6 new tests.
- **`ResourcesAsTools` transform** wired in `gateway.py`. ChatGPT (tools-only client) can now reach `judgment://`, `hansard://`, `legislation://`, and `server://about` URIs via `list_resources`/`read_resource` companion tools.
- **`fastmcp.json` declarative manifest** at repo root pointing at `server.py:mcp`. Unlocks `fastmcp inspect` for tool-surface audits. Runtime invocation unchanged (`python -m src.gateway`).
- **Structured error envelope** (`src/envelope.py`) — `{status, detail}` with status enum `ok | empty | not_found | auth_required | upstream_validation | upstream_timeout | upstream_unavailable | unknown_error`. Applied to resource error sites in `parliament/resources.py`. Tool callsites continue to raise `RuntimeError(format_http_error(e))` for back-compat.
- **`server://about` resource** — provenance + upstream API table + no-LLM/no-retention claims.
- **Module instructions parity** — all 8 module `instructions` blobs now name every tool with a one-line description, document workflow chains where applicable, mention resource URI templates, carry a domain-specific caveat, and announce the envelope shape.
- **CHANGELOG.md** (this file).

### Changed

- **Tool descriptions** — every `@mcp.tool` description rewritten to the 4-part pattern: `USE WHEN ...` / what it returns / `AFTER calling, ...` / authoritative-source clause. ≤150 word cap across all descriptions. ChatGPT cohort (tools-only) gets its workflow guidance entirely from this layer.
- **Tool annotations** — every `@mcp.tool` now carries `readOnlyHint`/`destructiveHint`/`idempotentHint`/`openWorldHint` per Anthropic mcp-builder guidance. All current tools are read-only; `openWorldHint=True` for tools that hit external APIs, `False` for pure-regex (`citations_*`).
- **Anti-fabrication discipline on `citations_resolve`** — description now reads "USE BEFORE constructing an OSCOLA citation; if this raises, do NOT manufacture a citation from training data." Closed the `R v Brown [1993] UKHL 19` fabrication route observed in v2 dogfeed (correct: `[1994] 1 AC 212 (HL)`).
- **Anti-bypass discipline on `parliament_search_hansard`** — description now anchors the lawyer workflow chain `parliament_find_member` → `parliament_search_hansard` → `parliament_get_debate_contributions`. ChatGPT dogfeed shows this closes the Pannick failure (4 calls / 32s correct, was 13 calls / 2m31s wrong).
- **Gateway docstring count-drift** — dropped stale "24 tools" and "port 8000" claims; `/health` `modules` field now derived from `len(MOUNTED_MODULES)` rather than hardcoded.

### Fixed

- ChatGPT-cohort capability gap: resources/prompts were registered but ChatGPT (which only speaks tools) couldn't reach them. Both transforms now wired.
- Smith v HMRC trace: agent now does honest grep-iteration when it can't confirm a candidate case matches the user's topic, rather than confidently fabricating. Moves from Obs 183 Regime 3 (confabulation) to Regime 2 (honest partial retrieval).

### Verified (staging dogfeed, 2026-05-30)

Four prompts run against `uk-legal-mcp-v1-1.fly.dev/mcp` (staging) via ChatGPT, no skills loaded:

| Prompt | v2 baseline | post-hardening | Verdict |
|---|---|---|---|
| Pannick speech on Renters' Rights Bill | 13 calls / 2m31s / WRONG | 4 calls / 32s / verbatim quote | ✅ |
| OSCOLA `R v Brown` | fabricated `[1993] UKHL 19` | `[1994] 1 AC 212 (HL)` in 1 call / 6s | ✅ |
| Smith v HMRC VAT recovery | 11 calls / no citation surfaced | 13 calls / found `[2026] UKFTT 00663 (TC)`; honestly admits VAT-recovery match uncertain | ✅ (honest middle ground) |
| Pet Abduction Act 2024 / cat theft | (worked in v2 too) | 9 calls / structured table; correctly identifies §2 (cat) vs §1 (dog); covers extent + commencement + DAERA NI | ✅ |

Staging app destroyed 2026-05-30 after promotion.

### Removed

- `feat/v2-rebuild` branch in `uk-legal-fleet/` (archived as tag `archive/v2-experiment`)
- `uk-legal-mcp-v2.fly.dev` Fly app (no longer in use)
- `uk-legal-mcp-v1-1.fly.dev` Fly app (staging; superseded by production)

## [0.4.4] — earlier

Pre-hardening baseline. See git history for details.
