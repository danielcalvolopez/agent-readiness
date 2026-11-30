# Check contracts — is-agentic.com & isitagentready.com

Evidence date: 2026-09-01, refreshed 2026-11-30 for the entries that say so. On mismatch, live scanner output wins over this file.

`source:` lines that cite `evidence/…` or `specs/…` point at the authoring
workspace these contracts were built in. Those files were never shipped in
this repo, so treat such citations as provenance notes, not files to open.
Entries refreshed on 2026-11-30 cite public URLs, and the Ora catalog and
scoring rules from that date are in `snapshots/`.

**is-agentic.com** (Is Agentic / Ora scanner, operated by Vercel Inc.) scores
0–100 across three pools: essential checks share an 80-point pool, recommended
checks share a 20-point pool, and bonus signals add up to 5 points without
becoming requirements. Each pool splits evenly across the checks eligible for
that site (not-applicable checks — e.g. no API, no OAuth, no MCP surface — are
excluded from the denominator, not failed), and a partial result earns
proportional credit. This equal-split rule is not stated in prose anywhere the
evidence checked; it is verified arithmetically against the reference site's own
report (10 passes + one 67% partial across 11 eligible essential checks:
`(10 + 0.67) × (80/11) = 77.60`, matching the observed 77.6/80). **That
77.6/80 figure is from the stale Aug-27 server-rendered snapshot, not the
current report** — the same evidence notes the server-rendered `/scan/<host>`
HTML page can lag the API (it still showed the Aug-27 97/100 snapshot while
the API returned the Sep-1 100/100 report); the arithmetic itself is what's
being verified here, not a claim about the reference site's present score. **Ora
publishes its full check catalog** — see "The Ora catalog" below — but the
*is-agentic report API* does not: its
`issues[]` array carries only failed or partial checks (`id`, `name`, `tier`,
`result`, `details`, `recommendation`) — passing checks can only be inferred
from `score_breakdown`'s `passing`/`total` counts per tier, never enumerated
by ID. Reports are stored snapshots with no age limit. Neither the API nor
`npx is-agentic` rescans a host that already has one, so verifying a fix means
running the audit skill's `scripts/isagentic_scan.py` (a forced scan with a
freshness gate, `verification.md` §2) and quoting the fresh `scanned_at`
against the baseline's.

**isitagentready.com** (Cloudflare, Inc.'s Agent Readiness Scanner) has no
weighted numeric score model: 24 checks (as of 2026-11-30), each resolving to
`pass`, `fail`, `neutral` (informational or not-applicable, excluded from
denominators) or `unableToCheck` (the scanner could not reach a verdict —
report it as not verified, never as a fail). They are grouped into five
categories — `discoverability`, `contentAccessibility`, `botAccessControl`,
`discovery`, `commerce`. A percentage is computed client-side per category
and overall as `passes / (checks − neutrals) × 100`; the response also
carries a server-side `level` (0–5). **The level ladder is published** in
<https://isitagentready.com/llms-full.txt> (fetched 2026-11-30):

| Level | Requires |
|---|---|
| 1 Basic Web Presence | 2 of 3: `robotsTxt`, `sitemap`, `linkHeaders` |
| 2 Bot-Aware | L1 + both `robotsTxtAiRules` and `contentSignals` |
| 3 Agent-Readable | L2 + `markdownNegotiation` |
| 4 Agent-Integrated | L3 + 1 of 4: `mcpServerCard`, `a2aAgentCard`, `agentSkills`, `apiCatalog` |
| 5 Agent-Native | L4 + 2 of 3: `webBotAuth`, all four L4 integration checks, auth metadata (`oauthDiscovery`, `oauthProtectedResource` or `authMd`) |

Informational checks never change the percentage: `searchForAgents`,
`personalAgentProtocol` and `webBotAuth` (which still counts toward L5), and
`oauthDiscovery` / `oauthProtectedResource` / `authMd` (excluded from the
percentage, but a pass counts toward L5). The `commerce` category (`x402`,
`mpp`, `ucp`, `acp`, `ap2`) is **scored only when the scan detects
e-commerce signals** (`isCommerce: true`); otherwise all five resolve
`neutral`. The docs show snake_case response fields, but the live API
returns camelCase — parse the live response. There is no published cache or
documented rate limit: every `POST /api/scan {url, enabledChecks?}` runs a
fresh live scan and returns a new `scannedAt`.

Additional scoring context, evidenced but outside the pool math above: Ora
scores four weighted layers — Discovery 20, Access 30, Usability 40,
Payments 10 (catalog counts in "The Ora catalog" below) — and a letter-grade scale (A+ 95–100, A 86–94,
B 70–85, C 48–69, D 28–47, F 0–27) for interpreting the rounded score. How
this four-layer breakdown reconciles with the essential/recommended/bonus
pools is **NOT VERIFIED**; treat both as descriptive framing of the same
underlying score, not two separate scores.
(source: evidence/scanner-docs.md:31-54,91-140,236-253; evidence/audit-skill-alignment.md:46-53)

Neither scanner has a check literally named for CORS headers; `CORS` and
`ratelimit`/`Retry-After` strings are absent from isitagentready's client
bundle and scan responses (grep-verified live, 2026-09-01). The rate-limit
response-header check belongs to is-agentic only (`rate-limit-headers`, see
below). (source: evidence/scanner-docs.md:227-235; specs/001-agent-remediation-skill/research.md:120-133)

---

## The Ora catalog — the machine source for is-agentic checks

Evidence date: 2026-11-30. `GET https://ora.ai/api/checks` → `200`, no key, no
rate limit observed.

```bash
curl -s https://ora.ai/api/checks
curl -s https://ora.ai/api/ranker/releases/3/rules   # scoring formula + rulesHash
```

```json
{ "contractVersion": "1.42.0", "scoringVersion": 3, "scoringRevision": 22,
  "rulesUrl": "https://ora.ai/api/ranker/releases/3/rules", "layers": [...], "checks": [...] }
```

138 checks as of 2026-11-30 (`contractVersion` 1.42.0) — 26 `required`,
66 `recommended`, 46 `emerging`; by layer: usability 79, accessibility 40,
discovery 14, payments 5. (2026-09-04 snapshot: 125 checks — 29/76/20;
usability 62, accessibility 41, discovery 16, payments 6.)

**The rules file states the formula** (published 2026-11-10): not-applicable
checks leave the denominator; `emerging` checks leave **both** numerator and
denominator; and a **score gate** caps Ora's score at **59** when any of
`agent-crawler-reachability`, `bot-detection` or `content-no-js` fails. No
amount of other work lifts a gated site above 59 on Ora. is-agentic scores on
its own 80/20/+5 system, and whether it applies this cap is unconfirmed: no
scan yet has had one of the three fail outright. Fix those three first either way.

**is-agentic scores a subset, and the old IDs are gone (verified 2026-11-30).**
Forced fresh scans of example.com (54, 14 eligible checks), news.ycombinator.com
(60, 16) and www.alkimi.org (100, 17) emitted only these IDs in `issues[]`, all
present in the current Ora catalog: `content-no-js`, `agent-friendly-404`,
`markdown-negotiation-vary`, `json-ld`, `org-schema-completeness`,
`agent-instruction`, `sitemap`, `metadata-completeness`, `trust-anchors`,
`brand-search-accuracy`. example.com serves no robots.txt, no llms.txt and no
canonical, yet no `robots-txt`, `llms-txt`, `llms-txt-exists` or
`canonical-correctness` issue appeared; the missing canonical surfaced only
inside `metadata-completeness`. So the entries below marked **not emitted**
(`canonical-correctness`, `robots-txt`, `ai-crawler-access`, `llms-txt`,
`ai-catalog`, `content-efficiency`, `https-and-transport`, `bot-protection`) are
not is-agentic checks today. Keep them as this skill's own diagnostics: they
still describe real defects. But never report one as an is-agentic failure,
and don't rename them to an Ora ID that is-agentic doesn't score either.

Each check carries: `id`, `name`, `description`, `layer`, `maxScore`, `bonus`,
`applicability`, `appliesTo`, `tier`, `maturity`, `draft`, `beta`, `specUrl`,
`recommendation`.

**What each field is good for:**

| Field | Use it for | Do not use it for |
|---|---|---|
| `recommendation` | the fix text for a check this file has no `###` section for | overriding a `###` section that exists — those are evidence-dated against observed behaviour; the catalog is the vendor's prose |
| `specUrl` | standards anchoring; only 18 of 125 have one, and `null` means the check is a scanner opinion, not a ratified spec | proof that a check is standards-backed — read the status class first |
| `applicability` | exclusions. Values observed: `domain-only` (80), `api` (16), `mcp` (14), `all` (11), `mcp-app` (4) | anything on isitagentready, which has no such concept |
| `maxScore` / `tier` | Ora's own weighting; sizing a check the live scan did not classify | **the tier for scoring an is-agentic run** — see the warning below |

> **The catalog's `tier` is Ora's, not is-agentic's.** is-agentic re-buckets
> them. Measured 2026-09-04: Ora calls `markdown-negotiation-vary`
> recommended/`maxScore` 1 and `trust-anchors` required, while the same day's
> is-agentic report returned them as **essential** and **recommended**
> respectively. For scoring, tiers stay runtime data read from that scan's own
> `issues[].tier` and `score_breakdown`. Use the catalog `tier` only to size a
> check the live scan has not classified for you.

**Fetch it at audit time, store it with the baseline, diff it against the
evidence-dated snapshot** — `snapshots/ora-checks-2026-11-30.json` and
`snapshots/ora-rules-v3-r22-2026-11-30.json` next to this file (compare
`contractVersion`, `scoringRevision` and `rulesHash` first; then IDs, `tier`,
`maxScore`). When a refresh lands, add the new snapshot rather than
overwriting the old one. A diff means the scorer's catalog moved — a different
event from a site regressing, and having both snapshots is the only way to tell
them apart afterwards.

---

## Status classes — what a check actually rests on

Every `###` entry carries a **`status:`** field. It answers a question the
scanners never do: *is this a standard, or is it one company's opinion?* That
distinction is what lets a future run tell **"the standard moved"** apart from
**"the scorer changed its mind"** — two events that look identical from a score
diff alone.

| Class | Meaning | What it implies |
|---|---|---|
| **`rfc`** | ratified RFC / W3C Recommendation | stable. If a check disagrees with the RFC, the scanner is wrong — say so and implement the RFC |
| **`ietf-wg-draft`** | IETF WG-adopted Internet-Draft, Standards Track | likely to land, syntax may still move. Safe to implement; re-verify on a version bump |
| **`individual-i-d`** | Internet-Draft with **no** WG adoption | one author's proposal. May expire. Implement only if the scorer requires it |
| **`w3c-cg-draft`** | W3C **Community** Group report | not a W3C Recommendation and not on the Rec track. A CG is any group of members, not a chartered WG |
| **`consortium-spec`** | published spec governed by a multi-vendor foundation or council — Agentic AI Foundation / Linux Foundation (MCP and its extensions, A2A, AI Catalog, AGENTS.md, x402), OpenAPI Initiative, FIDO Alliance (AP2), the UCP council | not a standards body, but no single vendor can change it alone. Versioned and governed; re-verify on a version bump |
| **`vendor-convention`** | published spec from one vendor (or one project) | real and widely implemented, but one party can change it without notice |
| **`scanner-opinion`** | no external spec at all | the scorer's product judgement. `specUrl` is `null` in the Ora catalog. It can change without notice and there is nothing to appeal to |

Two traps this field exists to expose:

- **`contentSignals`** looks standards-backed because AIPREF is a real IETF WG.
  `Content-Signal:` itself is Cloudflare's convention, and the draft that
  defined it — `draft-romm-aipref-contentsignals-00` — is an **expired
  individual I-D**, not a WG document.
- **`mcpServerCard`**: the scanner's path and the spec's path now diverge.
  SEP-2127 (MCP Server Cards) is **Final**, merged 2026-10-06 as extension
  `io.modelcontextprotocol/server-card`. It puts discovery in
  `/.well-known/ai-catalog.json` and recommends `<mcp-url>/server-card` for
  the card itself. isitagentready still passes only
  `/.well-known/mcp/server-card.json` (or `server-cards.json`, `mcp.json`).
  So the scanner's path is the legacy one, but dropping it fails a live check.
  Serve both.

No ratified "agent readiness" standard exists — IETF, W3C, ISO and NIST were
all checked on 2026-09-04 and none defines it (re-checked 2026-11-30: the IETF
chartered the DAWN WG for agent discovery, but it has adopted no draft yet).
What exists is ratified RFCs used as building blocks, WG drafts above them, CG
drafts and consortium specs above those, and vendor conventions on top. Full survey with URLs and page dates:
`specs/002-skill-review-and-standards/evidence/standards-landscape-2026-09-04.md`.

---

## is-agentic checks

Tier/weight below are stated only where the evidence states them. Where a
check's tier or weight is not recorded here, the Ora catalog above carries
Ora's own `tier`/`maxScore` for it — but the value that scores an is-agentic run
is still read from that scan's `issues[].tier` and
`score_breakdown` at run time, and is never hardcoded (Principle/decision D1,
`specs/001-agent-remediation-skill/research.md:106-118`). Row schema per
check: scanner, tier, weight, observes, pass, evidence_cmd, playbooks, source.

`agent-readiness-audit/SKILL.md` line numbers below are as recorded inside
`evidence/audit-skill-alignment.md` (that file states its own line numbers
refer to the original, locally-uninstalled `SKILL.md`, not to itself).

### content-no-js
- **scanner:** is-agentic
- **tier:** essential — audit skill calls it "the heaviest single check"; live evidence confirms essential tier
- **weight:** runtime data (pool ÷ eligible-count; observed ≈7.27 pts for the reference site's 11-eligible essential set on 2026-09-01 — varies per site)
- **status:** `scanner-opinion` — no spec defines a 500-character floor or a heading-depth rule
- **observes:** raw (no-JS) HTML of the homepage
- **pass:** one `<h1>` and ≥500 chars of visible text in the raw HTML response, non-flat heading structure. Live evidence recorded a real partial: "780 chars with H1 but flat heading structure" → 67% credit on an earlier reference-site snapshot.
- **evidence_cmd:** `curl -s https://$HOST/ | python3 -c "import re,sys; h=sys.stdin.read(); t=re.sub(r'\s+',' ',re.sub(r'<[^>]+>',' ',re.sub(r'(?is)<(script|style|noscript|svg|template)\b.*?</\1>',' ',h))); print(len(t.strip()))"` (expect ≥500); cross-check against the scanner: `curl -s "https://is-agentic.com/api/v1/report?url=https%3A%2F%2F$HOST" | jq '.score_breakdown.essential'`
- **playbooks:** playbook-nextjs-app-router.md (recipe evidenced: `evidence/reference-branch-recipes.md:46-75`); playbook-generic.md (fallback)
- source: agent-readiness-audit/SKILL.md:L75,205-206,268-272,345-364 (via evidence/audit-skill-alignment.md:16); evidence/scanner-docs.md:65-67,160-167

### canonical-correctness
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** essential (audit skill)
- **weight:** runtime data — not independently observed in live evidence
- **status:** `vendor-convention` — rel=canonical, long-standing web convention
- **observes:** the declared canonical of 2–3 interior pages
- **pass:** the canonical points at the page's own URL, never the root/shared-layout value
- **evidence_cmd:** `for p in /about /contact /case-studies /news; do echo -n "$p -> "; curl -s "https://$HOST$p" | grep -o '<link rel="canonical"[^>]*>' || echo MISSING; done`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:78-98`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L68,229-233,273-277,366-376 (via evidence/audit-skill-alignment.md:17); evidence/reference-branch-recipes.md:78-98

### agent-friendly-404
- **scanner:** is-agentic
- **tier:** essential — audit skill states it directly; live evidence's own table marks the literal check ID itself "NOT VERIFIED" (the behavior was only confirmed via an npm README sample for a different site) but agrees on essential tier, same pool as `content-no-js`.
- **weight:** runtime data
- **status:** **`rfc`** — RFC 9110 status semantics
- **observes:** response for a nonexistent path
- **pass:** real HTTP 404/410, not `200` + app shell; body links `/llms.txt`, `/sitemap.xml`, docs, `/openapi.json`; markdown body under Accept negotiation for full credit
- **evidence_cmd:** `curl -s -o /dev/null -w "%{http_code}" https://$HOST/does-not-exist-xyz`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:248-269`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L74,224-226,378-385 (via evidence/audit-skill-alignment.md:18); evidence/scanner-docs.md:68

### markdown-negotiation-vary
- **scanner:** is-agentic
- **tier:** essential (audit skill)
- **weight:** runtime data
- **status:** `vendor-convention` — Cloudflare "Markdown for Agents" / acceptmarkdown.com, built on RFC 9110 negotiation and RFC 7763 `text/markdown`; the `406` criterion is `scanner-opinion`
- **observes:** response to `Accept: text/markdown` on negotiated page paths, and to an unsupported explicit `Accept`
- **pass:** four criteria — serves `text/markdown` for `Accept: text/markdown`; `Vary: Accept` is **appended**, never overwrites `Vary` values the framework or host already sets; `406` for a genuinely unsupported explicit type; q-values honored
- **evidence_cmd:** `curl -sI -H "Accept: text/markdown" https://$HOST/ | grep -i 'content-type\|vary'` and `curl -s -o /dev/null -w "%{http_code}" -H "Accept: application/vnd.nonexistent" https://$HOST/`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:273-362`); playbook-generic.md
- **note:** distinct from isitagentready's own `markdownNegotiation` check below — same underlying behavior, different scanner/ID/scoring; one implementation typically satisfies both.
- source: agent-readiness-audit/SKILL.md:L73,216-221,387-395 (via evidence/audit-skill-alignment.md:19); evidence/reference-branch-recipes.md:273-362

### sitemap
- **scanner:** is-agentic
- **tier:** not stated — runtime data, read from `issues[].tier`
- **weight:** runtime data
- **status:** `vendor-convention` — sitemaps.org 0.9
- **observes:** `/sitemap.xml`
- **pass:** present, absolute URLs, real `lastmod`, declared in robots.txt
- **evidence_cmd:** `curl -s https://$HOST/sitemap.xml | head -20`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:133-161`); playbook-generic.md
- **note:** distinct from isitagentready's own `sitemap` check below.
- source: agent-readiness-audit/SKILL.md:L64,422-424 (via evidence/audit-skill-alignment.md:20); evidence/reference-branch-recipes.md:133-161

### llms-txt
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `vendor-convention` — llmstxt.org v2.1 (2026-11) — Answer.AI, self-described as open for community input. `llms-full.txt` is an ecosystem convention, not part of the spec
- **observes:** `/llms.txt` or `/.well-known/llms.txt` (Ora `llms-txt-exists`, required: ≥100 characters of real content, not an HTML page), and `/llms-full.txt`
- **pass:** present and llmstxt.org-v2.1 compliant — required H1 naming the project, `>` blockquote summary, optional free markdown (H3+ subheadings allowed), H2-delimited link sections (each may open with a one-paragraph summary), `.md`-linked entries with descriptions. v2.1 allows relative links when the top section carries a `Base URL:` line; absolute URLs remain valid. The "Optional" section was dropped from the spec in v2.1. v2 discovery: `rel="describedby"` → llms.txt and `rel="alternate" type="text/markdown"` → a page's markdown, as `<link>` or `Link:` header
- **evidence weight:** low. No major AI vendor documents consuming llms.txt; Google says no special AI files are needed; Ahrefs (May 2026, 137K domains) found ~97% of llms.txt files got zero requests in a month. Cheap to ship, but say so in the report rather than presenting it as a ranking lever
- **evidence_cmd:** `curl -sI https://$HOST/llms.txt | grep -i content-type` and `curl -s https://$HOST/llms.txt | head -5`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:164-200`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L64-65,410-418 (via evidence/audit-skill-alignment.md:21); evidence/scanner-docs.md:305-313; evidence/reference-branch-recipes.md:164-200

### agent-instruction
- **scanner:** is-agentic
- **tier:** recommended, same pool
- **weight:** runtime data
- **status:** `scanner-opinion` — AGENTS.md is a `consortium-spec` (Agentic AI Foundation) with "no required fields"; the "When to use this" criterion is Ora’s
- **observes:** an agent-instruction file (llms.txt or a dedicated file, e.g. under `/.well-known/agent-skills/`)
- **pass:** explicit when-to-use guidance naming best-fit use cases; audit skill's version of the same check requires a literal `## When to use this` section naming concrete jobs, the exact endpoint, and what the site is *not* for — generic marketing copy scores zero. Currently partial on the reference site.
- **evidence_cmd:** `curl -s https://$HOST/llms.txt | grep -A6 "When to use"`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:164-200`); playbook-generic.md
- source: evidence/scanner-docs.md:75,163-167; agent-readiness-audit/SKILL.md:L66,419-421 (via evidence/audit-skill-alignment.md:22); evidence/reference-branch-recipes.md:164-200

### robots-txt
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** **`rfc`** — RFC 9309 Robots Exclusion Protocol
- **observes:** `/robots.txt`
- **pass:** published; note the audit skill's own caveat that is-agentic may not penalize outright absence of this file (its own citation is uncertain on that point)
- **evidence_cmd:** `curl -s https://$HOST/robots.txt`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:102-129`); playbook-generic.md
- **note:** distinct from isitagentready's own `robotsTxt` check below.
- source: agent-readiness-audit/SKILL.md:L64,262-266,422 (via evidence/audit-skill-alignment.md:23); evidence/reference-branch-recipes.md:102-129

### ai-crawler-access
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** **`rfc`** — RFC 9309 (the syntax); the AI-crawler UA list itself is vendor convention
- **observes:** named AI crawler `User-agent` rules in `/robots.txt`, plus whether CDN bot protection overrides them
- **pass:** the ten named crawlers allowed (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User, Google-Extended, Applebot-Extended) **and** CDN-level bot protection (e.g. Cloudflare "Block AI Scrapers"/Bot Fight Mode) checked separately so it does not silently override robots.txt
- **note (2026-11-30):** `bot-detection` / `agent-crawler-reachability` (Ora, score gate) test the four agents that act for users and search — ChatGPT-User, OAI-SearchBot, Claude-User, PerplexityBot — through the WAF as well as robots.txt. Newer vendor tokens worth a policy decision, not required by any check: `Claude-Agent` (Anthropic-hosted browsers), `Google-Agent`, `OAI-AdsBot`, `MistralAI-Index`, `MistralAI-Training`, `MistralAI-User`, `Amzn-SearchBot`, `Amzn-User`, `meta-webindexer`, `Google-GeminiNotebook` (`Google-NotebookLM` is legacy). User-initiated fetchers at OpenAI, Google, Perplexity, Meta and Amazon may ignore robots.txt by vendor policy; Anthropic's and Mistral's follow it
- **evidence_cmd:** `curl -s https://$HOST/robots.txt | grep -iA3 'gptbot\|claudebot\|perplexitybot'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:102-129`); playbook-generic.md
- **note:** distinct from isitagentready's own `robotsTxtAiRules` check below — overlapping subject, separate scanner/ID.
- source: agent-readiness-audit/SKILL.md:L262,424-428 (via evidence/audit-skill-alignment.md:24); evidence/reference-branch-recipes.md:102-129

### openapi-spec
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `consortium-spec` — OpenAPI Specification 3.2.x (3.2.1, 2026-09-10; OpenAPI Initiative, Linux Foundation)
- **observes:** presence and linkage of an OpenAPI document
- **pass:** OpenAPI 3.1 at `/openapi.json`, linked from `<head>` via `rel="service-desc"`, from `/llms.txt`, and from `/.well-known/api-catalog`
- **evidence_cmd:** `curl -s https://$HOST/openapi.json | python3 -m json.tool > /dev/null && echo valid`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:418-443`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L67,397-401 (via evidence/audit-skill-alignment.md:25); evidence/reference-branch-recipes.md:418-443

### json-error-responses
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** **`rfc`** — RFC 9457 Problem Details for HTTP APIs
- **observes:** API error responses, including unknown routes and wrong HTTP methods
- **pass:** RFC 9457 `application/problem+json` with a stable machine `code` and human `resolution`, on unknown routes and wrong methods too, not just documented success paths
- **evidence_cmd:** `curl -s -o /dev/null -w "%{http_code} %{content_type}\n" https://$HOST/api/nonexistent`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:366-414`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L79,270-272,402-404 (via evidence/audit-skill-alignment.md:26); evidence/reference-branch-recipes.md:366-414; evidence/scanner-docs.md:315-323 (RFC 9457 field shape)

### api-schema-analysis
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `consortium-spec` — OpenAPI 3.2.x (OpenAPI Initiative)
- **observes:** the OpenAPI operation objects
- **pass:** every operation has a unique `operationId`, a `description`, typed parameters, and a response schema
- **evidence_cmd:** `curl -s https://$HOST/openapi.json | jq '[.paths[][] | {operationId, description}]'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:418-443`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L397,401-403 (via evidence/audit-skill-alignment.md:27); evidence/reference-branch-recipes.md:418-443

### function-calling-compat
- **scanner:** is-agentic
- **tier:** recommended, same pool
- **weight:** runtime data
- **status:** `consortium-spec` — OpenAPI 3.2.x (OpenAPI Initiative)
- **observes:** the same OpenAPI operation objects as `api-schema-analysis`
- **pass:** operations carry unique `operationId`s, typed schemas, and descriptions good enough for direct LLM tool-definition conversion. Live evidence recorded a real partial on the reference site: "4/4 operationIds, 2/4 typed schemas."
- **evidence_cmd:** `curl -s https://$HOST/openapi.json | jq '[.paths[][] | select(.operationId!=null)] | length'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:418-443`); playbook-generic.md
- source: evidence/scanner-docs.md:73,165-166; agent-readiness-audit/SKILL.md:L397-404 (via evidence/audit-skill-alignment.md:28)

### json-ld
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `vendor-convention` — Schema.org (W3C CG vocabulary); no agent-specific types exist
- **observes:** server-rendered `<script type="application/ld+json">` blocks
- **pass:** at least one server-rendered JSON-LD block present (not client-injected)
- **evidence_cmd:** `curl -s https://$HOST/ | grep -c 'application/ld+json'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:203-245`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L76,430-432 (via evidence/audit-skill-alignment.md:29); evidence/reference-branch-recipes.md:203-245

### org-schema-completeness
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `vendor-convention` — Schema.org Organization
- **observes:** the `Organization` node inside the JSON-LD graph
- **pass:** `Organization` with `contactPoint` (`contactType` + email/phone) **and** `address` (`PostalAddress`). Both are required for full credit, not either/or. **`sameAs` is NOT required** (corrected 2026-09-04)
- **evidence_cmd:** `curl -s https://$HOST/ | grep -o '"@type":"Organization".*' | head -c 2000`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:203-245`); playbook-generic.md
- **correction (2026-09-04):** this entry previously required "`sameAs` with ≥3 real, verified profiles", inherited from the audit skill's inline reference. Two independent sources say otherwise. Ora's own `recommendation` for the check: *"Add Organization JSON-LD that includes both contactPoint (with email/phone and contactType) and address (PostalAddress). This lets AI verify your business legitimacy and answer contact queries."* — `sameAs` unmentioned. And a production preview scan cleared the check with a single profile present. The cost of the wrong fact is on record: an agent following it made confirmed-official social-profile URLs a **blocking** question to the user (`evidence/red-baselines-2026-09-04.md`, T1). `sameAs` is still worth publishing — it just does not gate this check
- source: ora.ai/api/checks 2026-09-04 (`evidence/ora-api-checks-2026-09-04.json`); `evidence/fixture-isagentic-preview.json`; superseded: agent-readiness-audit/SKILL.md:L76,430-435 (via evidence/audit-skill-alignment.md:30)

### trust-anchors
- **scanner:** is-agentic
- **tier:** recommended, same pool (live evidence) — tier NOT VERIFIED beyond that
- **weight:** runtime data
- **status:** `scanner-opinion` — no spec requires /about, /contact, /privacy at 500 chars
- **observes:** `/about`, `/contact`, `/privacy`
- **pass:** real pages exist at `/about`, `/contact` and `/privacy`, each independently carrying ≥500 chars of visible text. **Confirmed 2026-09-04** against Ora's own `recommendation`: *"Publish real /about, /contact, and /privacy pages with at least 500 characters of content each. These are the pages AI agents check to verify your business is legitimate before recommending you."* No open discrepancy — this entry is the only statement of the criterion anywhere in either skill.
- **evidence_cmd:** `for p in about contact privacy; do curl -s https://$HOST/$p | python3 -c "import sys,re; print(len(re.sub('<[^>]+>',' ',sys.stdin.read())))"; done`
- **playbooks:** playbook-generic.md (no framework-specific recipe evidenced; the audit skill's json-ld/org-schema recipe does not cover this literal check's criterion)
- source: ora.ai/api/checks 2026-09-04 (`evidence/ora-api-checks-2026-09-04.json`); evidence/scanner-docs.md:74

### metadata-completeness
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `vendor-convention` — OpenGraph + rel=canonical + html lang
- **observes:** four presence-only signals in the rendered `<head>`
- **pass:** exactly `<link rel="canonical">`, `<html lang="…">`, `og:image`, `og:type` all present (presence only — value correctness of the canonical is the separate `canonical-correctness` check)
- **evidence_cmd:** `curl -s https://$HOST/ | grep -oE '<link rel="canonical"[^>]*>|<html[^>]*lang="[^"]*"|og:image|og:type'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:78-98`, canonical half); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L77,273-277,437-441 (via evidence/audit-skill-alignment.md:32)

### mcp-server
- **scanner:** is-agentic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `consortium-spec` — MCP spec 2026-07-28 (Agentic AI Foundation). Server cards are the SEP-2127 extension (Final, merged 2026-10-06)
- **observes:** an MCP server or manifest. Ora catalog 2026-11-30: `required`, `maxScore` 10; Streamable HTTP transport for full score. The card itself is a separate Ora check, `mcp-server-card` (emerging, bonus): a card at `<mcp-url>/server-card` or listed in `/.well-known/ai-catalog.json`; Ora still reads `/.well-known/mcp/server-card.json` for a single-server site but says the extension does not recommend it
- **pass:** a reachable MCP server; card discoverable through the catalog or the legacy path
- **evidence_cmd:** `curl -s https://$HOST/.well-known/ai-catalog.json | jq '.entries[] | select(.type=="application/mcp-server-card+json") | .url // "inline"'` then fetch that URL; legacy: `curl -s https://$HOST/.well-known/mcp/server-card.json | python3 -m json.tool > /dev/null && echo valid`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:533-547`); playbook-generic.md
- **note:** distinct from isitagentready's own `mcpServerCard` check below, which reads only the legacy `.well-known/mcp/` paths. Serve the card at both locations.
- source: ora.ai/api/checks 2026-11-30 (`mcp-server`, `mcp-server-card`); SEP-2127 (modelcontextprotocol/modelcontextprotocol `seps/2127-mcp-server-cards.md`, fetched 2026-11-30); earlier: agent-readiness-audit/SKILL.md:L237,443-445 (via evidence/audit-skill-alignment.md:33); evidence/reference-branch-recipes.md:533-547

### ai-catalog
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `vendor-convention` (ARD) / `consortium-spec` (AI Catalog) — two specs now, two paths. ARD v0.91 (ards-project): `/.well-known/ard.json` plus `rel="ard"` (HTML `<link>` or HTTP `Link`). AI Catalog v0.9 RC (Agent-Card, Linux Foundation): `/.well-known/ai-catalog.json`, which ARD now calls its *predecessor*
- **observes:** Ora catalog 2026-11-30 splits this into `ard-catalog` (required, discovery, `maxScore` 1: `/.well-known/ard.json` or a `rel="ard"` link; legacy `ai-catalog.json` still read), `ard-entries-valid` (recommended, `maxScore` 2: every entry has a domain-anchored `urn:air` identifier, `displayName`, media `type`, and exactly one of `url`/`data`), and `ai-catalog-published` (emerging, bonus: a valid catalog at `/.well-known/ai-catalog.json`)
- **pass:** `ard.json` present with valid entries, **and** `ai-catalog.json` present for the bonus and for isitagentready's `ard`
- **evidence_cmd:** `curl -s https://$HOST/.well-known/ard.json | jq '.entries | length'`; `curl -sI https://$HOST/ | grep -i 'rel="ard"'`; `curl -s https://$HOST/.well-known/ai-catalog.json | jq '{specVersion, n: (.entries|length)}'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:447-473`); playbook-generic.md §5
- **note:** not the same spec as isitagentready's `apiCatalog` check (RFC 9727 `/.well-known/api-catalog`). isitagentready's `ard` fix text still names `ai-catalog.json`, while Ora and Lighthouse 13.5+ name `ard.json`. Serve both files with the same entries; one file no longer covers both scanners.
- source: ora.ai/api/checks 2026-11-30; ards-project/ard-spec `spec/ard.md` §5.1 (v0.91, fetched 2026-11-30); isitagentready.com/llms-full.txt (fetched 2026-11-30); earlier: agent-readiness-audit/SKILL.md:L237,443-445 (via evidence/audit-skill-alignment.md:34); evidence/reference-branch-recipes.md:447-473

### cli-tool
- **scanner:** is-agentic
- **tier:** recommended, same pool
- **weight:** runtime data
- **status:** `scanner-opinion` — no spec requires a published CLI
- **observes:** npm, PyPI, or Homebrew registries
- **pass:** a real published package (a thin API wrapper exposing a `--json` flag suffices per the audit skill); `--offline-fixtures`/no-egress makes this not-applicable rather than failed
- **currently failing on the reference site** and accepted as an out-of-scope product decision on the reference branch, not a planned fix — bonus signals covered the score gap instead
- **evidence_cmd:** `curl -s https://registry.npmjs.org/<package-name>` or `npm view <package-name> version`
- **playbooks:** playbook-generic.md only — explicitly out of scope on the reference branch
- source: evidence/scanner-docs.md:70,165; agent-readiness-audit/SKILL.md:L167-168,443-448 (via evidence/audit-skill-alignment.md:35); evidence/reference-branch-recipes.md:594-598

### content-efficiency
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `scanner-opinion` — the 5% text-to-bytes ratio is Ora’s own threshold
- **observes:** ratio of visible text to total HTML bytes
- **pass:** visible text ≥5% of HTML bytes
- **evidence_cmd:** compare `curl -s https://$HOST/ | wc -c` against the visible-text byte count from the `content-no-js` extraction command above
- **playbooks:** playbook-nextjs-app-router.md (usually a byproduct of the `content-no-js` fix, `evidence/reference-branch-recipes.md:46-75`); playbook-generic.md
- source: agent-readiness-audit/SKILL.md:L75,207,450-454 (via evidence/audit-skill-alignment.md:36)

### agentic-search-specific
- **scanner:** is-agentic
- **tier:** recommended, same pool — live evidence flags the tier itself as NOT VERIFIED even though it lists it under "recommended"
- **weight:** runtime data
- **status:** `scanner-opinion` — externally-indexed judgement
- **observes:** developer-resource discoverability via search and internal linking
- **pass:** developer resources findable via search / listed in `/llms.txt`; audit skill's fuller version: product name in every docs `<title>`/`<h1>`, predictable URLs, everything present in llms.txt, `AGENTS.md` in the public repo. Findability, not existence — this check moves with search-indexing lag; do not churn waiting on it after a correct deploy.
- **evidence_cmd:** `curl -s https://$HOST/developers | grep -o "<title>[^<]*</title>"`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:418-443`); playbook-generic.md
- source: evidence/scanner-docs.md:77; agent-readiness-audit/SKILL.md:L69,456-459 (via evidence/audit-skill-alignment.md:37); evidence/reference-branch-recipes.md:418-443

### brand-search-accuracy
- **scanner:** is-agentic
- **tier:** recommended, same pool — live evidence flags the tier itself as NOT VERIFIED
- **weight:** runtime data
- **status:** `scanner-opinion` — externally-indexed judgement
- **observes:** whether a brand-name search surfaces the site's pages
- **pass:** name search surfaces the site's pages; audit skill's fuller framing: consistent NAP (name/address/phone), press links resolving to the apex canonical, no redirect chains. Moves over weeks via external signals — never blocks a release on it.
- **evidence_cmd:** no reliable direct probe; read the scanner's own finding: `curl -s "https://is-agentic.com/api/v1/report?url=https%3A%2F%2F$HOST" | jq '.issues[] | select(.id=="brand-search-accuracy")'`
- **playbooks:** playbook-generic.md only — this is an ongoing external-signal check, not a deploy
- source: evidence/scanner-docs.md:76; agent-readiness-audit/SKILL.md:L456,459-461 (via evidence/audit-skill-alignment.md:38); evidence/reference-branch-recipes.md:594-598

### https-and-transport
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** **`rfc`** — TLS / HSTS RFCs
- **observes:** transport-layer HTTP headers (header-dependent; audit skill lists it only in its degraded-mode "not checkable" table)
- **pass:** NOT VERIFIED — neither evidence file publishes an explicit pass criterion for this check
- **evidence_cmd:** `curl -sI https://$HOST/`
- **playbooks:** none evidenced — playbook-generic.md only, pending a concrete recipe
- source: agent-readiness-audit/SKILL.md:L78 (via evidence/audit-skill-alignment.md:39)

### bot-protection
- **scanner:** is-agentic — **not emitted as of 2026-11-30** (see "The Ora catalog"); kept as a diagnostic
- **tier:** not stated — runtime data
- **weight:** runtime data
- **status:** `scanner-opinion` — Ora’s judgement about CDN behaviour
- **observes:** header/CDN-level bot-protection behavior (header-dependent; degraded-mode-only listing)
- **pass:** NOT VERIFIED — no explicit pass criterion published in either evidence file
- **evidence_cmd:** `curl -sI https://$HOST/ -H "User-Agent: GPTBot"`
- **playbooks:** none evidenced — playbook-generic.md only
- source: agent-readiness-audit/SKILL.md:L78 (via evidence/audit-skill-alignment.md:40)

### rate-limit-headers
- **scanner:** is-agentic
- **tier:** recommended, same pool
- **weight:** runtime data
- **status:** **`ietf-wg-draft`** — draft-ietf-httpapi-ratelimit-headers-11 (HTTPAPI WG, Standards Track)
- **observes:** RFC RateLimit response headers and `Retry-After` on a live `429` response
- **pass:** standard `RateLimit-*` headers and `Retry-After` observed on a live response and documented in the OpenAPI spec; documentation without a live observed header only earns partial credit
- **evidence_cmd:** `curl -sI -X POST https://$HOST/api/contact | grep -i ratelimit`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:550-568`); playbook-generic.md
- **note:** this is the same check the audit skill names `rate-limit-signalling` in its own degraded-mode table, where it states "no remediation recipe exists for it" in `SKILL.md` itself. The reference branch authored a working recipe independently (`playbook-nextjs-app-router.md` above); per D2 in research.md, ownership belongs to is-agentic, not isitagentready.
- source: evidence/scanner-docs.md:72,227-234; agent-readiness-audit/SKILL.md:L78 (via evidence/audit-skill-alignment.md:41); evidence/reference-branch-recipes.md:550-568; specs/001-agent-remediation-skill/research.md:120-133 (D2)

### api-versioning-policy
- **scanner:** is-agentic
- **tier:** recommended, same pool (weight observed ≈0.95 pts for the reference site's eligible set on 2026-09-01 — site-specific, not fixed)
- **weight:** runtime data
- **status:** **`rfc`** — RFC 9745 Deprecation header
- **observes:** URL-path or header API versioning plus deprecation signaling
- **pass:** `/v1/`-style URL-path versioning or header versioning declared in the OpenAPI spec, **and** documented deprecation signaling (`Sunset`/`Deprecation` header or a stated timeline). Currently failing on the reference site.
- **evidence_cmd:** `curl -s https://$HOST/openapi.json | jq '.servers, .info.description' | grep -i "v1\|deprecat"`
- **playbooks:** none evidenced — playbook-generic.md only
- **note:** not present in the audit skill's inventory — is-agentic-only, evidenced solely from live scan data.
- source: evidence/scanner-docs.md:69,165

### public-api-docs
- **scanner:** is-agentic
- **tier:** recommended, same pool
- **weight:** runtime data
- **status:** `consortium-spec` — OpenAPI 3.2.x (OpenAPI Initiative)
- **observes:** discoverability and homepage linkage of API documentation
- **pass:** API docs exist at a discoverable URL (`/docs`, `/api`, `/developers`) **and** are linked from the homepage. Live evidence recorded a real partial on the reference site: "found at /developers but not linked from homepage."
- **evidence_cmd:** `curl -s https://$HOST/ | grep -o 'href="/developers"'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:418-443` — add the homepage link); playbook-generic.md
- **note:** not present in the audit skill's inventory — is-agentic-only.
- source: evidence/scanner-docs.md:71,165-166; evidence/reference-branch-recipes.md:418-443

### Payments checks (`mpp-support`, `x402-support`, `ucp-support`, `acp-support`, `agent-wallet-checkout`)
- **scanner:** is-agentic
- **tier:** Ora catalog 2026-11-30: all five `required`, layer `payments` (weight 10). `maxScore`: `mpp-support` 2, `x402-support` 2, `ucp-support` 3, `acp-support` 3, `agent-wallet-checkout` 3. Read the live scan's `issues[].tier` for scoring. There is no AP2 check
- **weight:** runtime data. Rules `paymentScoring: best-path`: one working way to pay is enough, so the checks overlap rather than add up
- **status:** see the matching isitagentready entries below (`mpp`, `x402`, `ucp`, `acp`)
- **observes:** `mpp-support`: a `WWW-Authenticate: Payment` challenge on a 402 with `id`, `realm`, `method`, `intent`, `request`. `x402-support`: a 402 with a base64 `PAYMENT-REQUIRED` header (`x402Version: 2`, `resource`, `accepts`). `ucp-support`: `/.well-known/ucp` with a dated `version`, the `dev.ucp.shopping.checkout` capability and a payment handler. `acp-support`: `/.well-known/acp.json` plus a live checkout endpoint. `agent-wallet-checkout`: a wallet handler (Shop Pay, Google Pay, or `com.stripe.payments` with `link`) in the UCP profile
- **pass:** **only if agents should transact on the site.** All five are `domain-only` and excluded when no commerce surface is identified — never "fix" them on a site that sells nothing.
- **evidence_cmd:** `curl -s https://$HOST/.well-known/ucp | jq '.ucp.version'`; `curl -s https://$HOST/.well-known/acp.json | jq '.protocol'`; for MPP/x402, `curl -si <a known paid route> | grep -i 'www-authenticate: payment\|payment-required'` (needs a URL from the user)
- **playbooks:** playbook-generic.md §17 only — product decision
- source: ora.ai/api/checks and ora.ai/api/ranker/releases/3/rules, 2026-11-30

---

### oauth-support
- **scanner:** is-agentic
- **tier:** Ora catalog says `required`, `maxScore` 5 — **read the live scan's `issues[].tier` for scoring**; is-agentic re-buckets
- **weight:** runtime data (Ora `maxScore` 5 — the heaviest single check in the catalog)
- **status:** scanner-opinion for the check itself (`specUrl: null`); the artefacts it asks for are `rfc` — RFC 8414 authorization server metadata, RFC 9728 protected resource metadata
- **observes:** OAuth 2.0 support, **or** an explicitly open API needing no keys at all
- **pass:** Ora's description — *"Agents need a standard way to sign in. We check for OAuth 2.0, or an explicitly open API that needs no keys at all."* Its recommendation: *"Implement OAuth 2.0 for API authentication. Publish your authorization server metadata at /.well-known/oauth-authorization-server."*
- **evidence_cmd:** `curl -s -o /dev/null -w "%{http_code}\n" https://$HOST/.well-known/oauth-authorization-server`
- **playbooks:** playbook-generic.md §17 (`oauthDiscovery` / `oauthProtectedResource`)
- **note:** **product decision, never a code fix.** Publishing RFC 8414 metadata for an authorization server you do not operate is fabrication — a site that delegates login to a third-party IdP does not thereby have one to advertise. The second half of the criterion is the real option for most sites: an API that genuinely needs no keys, documented as such. If neither is true, this is `accepted-gap`, documented in `auth.md` (playbook-generic.md §4)
- source: ora.ai/api/checks 2026-09-04 (`evidence/ora-api-checks-2026-09-04.json`); RED evidence `evidence/red-baselines-2026-09-04.md` T1

### onboarding-friction
- **scanner:** is-agentic
- **tier:** Ora catalog says `recommended`, `maxScore` 2 — read the live scan's `issues[].tier` for scoring
- **weight:** runtime data
- **status:** scanner-opinion (`specUrl: null`) — no standard defines this; it is Ora's product judgement
- **observes:** whether an agent can go from discovery to a first successful API call with no human in the loop
- **pass:** Ora's recommendation — *"Offer a free tier or trial, self-serve API key generation, and a sandbox environment. Agents can't fill out 'contact sales' forms."*
- **evidence_cmd:** none automatable — this is a product-surface judgement. Read the scan's own `details` string for what it observed; is-agentic may return an empty `recommendation`
- **playbooks:** none — no code recipe exists, and one would be a product build
- **note:** **product decision.** It changes how customers sign up, so it is never covered by a blanket delegation (SKILL.md Phase 2). Size it from the scan's `score_breakdown` before proposing work: at `maxScore` 2 it is usually a fraction of what a single essential check is worth
- source: ora.ai/api/checks 2026-09-04 (`evidence/ora-api-checks-2026-09-04.json`); RED evidence `evidence/red-baselines-2026-09-04.md` T1

## isitagentready checks

Default presets (from the client bundle, live-verified): "All Checks" runs
every check **except** `a2aAgentCard` and `ap2` — though a bare `POST
/api/scan` without an explicit `enabledChecks` list still ran `a2aAgentCard`
server-side on 2026-09-01, so this exclusion is not fully reliable; "Content
Site" = `discoverability` + `contentAccessibility` + `botAccessControl` only;
"API / Application" = everything except `commerce` and `a2aAgentCard`/`ap2`.
There are no per-check tiers or weights anywhere on this scanner — every
check's `tier`/`weight` field below is "none (pass/fail/neutral only)"; do
not invent one. (source: evidence/scanner-docs.md:195-200)

### robotsTxt
- **scanner:** isitagentready
- **category:** discoverability
- **spec:** RFC 9309
- **tier / weight:** none (pass/fail/neutral)
- **status:** **`rfc`** — RFC 9309 Robots Exclusion Protocol
- **observes:** `GET /robots.txt`
- **pass:** exists, plain text, `200`, valid format
- **evidence_cmd:** `curl -s https://$HOST/robots.txt`
- **playbooks:** playbook-generic.md (`evidence/reference-branch-recipes.md:102-129`)
- source: evidence/scanner-docs.md:191,204

### sitemap
- **scanner:** isitagentready
- **category:** discoverability
- **spec:** (no external RFC cited; sitemap.xml convention)
- **tier / weight:** none
- **status:** `vendor-convention` — sitemaps.org 0.9
- **observes:** `sitemap.xml`
- **pass:** exists with valid structure; referenced from robots.txt
- **evidence_cmd:** `curl -s https://$HOST/sitemap.xml | head`
- **playbooks:** playbook-generic.md (`evidence/reference-branch-recipes.md:133-161`)
- source: evidence/scanner-docs.md:191,205

### linkHeaders
- **scanner:** isitagentready
- **category:** discoverability
- **spec:** RFC 8288
- **tier / weight:** none
- **status:** **`rfc`** — RFC 8288 Web Linking
- **observes:** HTTP `Link` response headers
- **pass:** agent-useful relations present — the reference site passes with `api-catalog`, `service-desc`, `describedby`
- **evidence_cmd:** `curl -sI https://$HOST/ | grep -i '^link:'`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:447-473`, `next.config.ts headers()`); playbook-generic.md §5
- source: evidence/scanner-docs.md:191,206

### dnsAid
- **scanner:** isitagentready
- **category:** discoverability
- **spec:** draft-mozleywilliams-dawn-dnsaid (renamed from `-dnsop-dnsaid`); RFC 9460 (SVCB)
- **tier / weight:** none
- **status:** **`individual-i-d`** — draft-mozleywilliams-dawn-dnsaid-00 (2026-11-02), aimed at the newly chartered IETF DAWN WG but NOT yet adopted by it
- **observes:** a DNS discovery record
- **pass:** discovery record found — the reference site passes at `_index._agents.the reference site`
- **evidence_cmd:** `dig +short SVCB _index._agents.$HOST` (a DNS record — not an HTTP probe)
- **playbooks:** none evidenced — this is a DNS-zone action outside the application repo, not a code recipe
- **note:** two different DNS-AID record names appear across the evidence — this check's own record is `_index._agents` (scanner-docs.md), while the MCP route's own code comment references a separate `_mcp._agents` record as its discovery channel (reference-branch-recipes.md). Treat them as two distinct advertisement channels under the same draft-dnsaid convention, not a typo of one another.
- source: evidence/scanner-docs.md:191,207; evidence/reference-branch-recipes.md:546

### markdownNegotiation
- **scanner:** isitagentready
- **category:** contentAccessibility
- **spec:** Cloudflare "Markdown for Agents" convention (acceptmarkdown.com)
- **tier / weight:** none
- **status:** `vendor-convention` — Cloudflare "Markdown for Agents" (the scanner's own spec link), over RFC 9110 negotiation and RFC 7763 `text/markdown`
- **observes:** response to `Accept: text/markdown`
- **pass:** "Site supports Markdown for Agents" — server responds `Content-Type: text/markdown; charset=utf-8` with `Vary: Accept`
- **evidence_cmd:** `curl -sI -H "Accept: text/markdown" https://$HOST/ | grep -i content-type`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:273-362` — same implementation satisfies is-agentic's `markdown-negotiation-vary` above); playbook-generic.md §11
- source: evidence/scanner-docs.md:191,208; evidence/scanner-docs.md:325-333 (acceptmarkdown.com spec detail)

### searchForAgents
- **scanner:** isitagentready
- **category:** contentAccessibility
- **spec:** Cloudflare "Search for Agents" (developers.cloudflare.com/ai-search/how-to/search-for-agents/). Optional `QUERY` method is RFC 10008.
- **tier / weight:** none. The scanner's own skill says this check is "informational and does not affect the readiness level or score", yet a missing endpoint resolves to `fail`, not `neutral` (example.com, 2026-11-30). Opt-in: it is a product-surface question in SKILL.md Phase 2, never `fix-now` by default or under delegation. Build it only if the user wants the endpoint or an all-green report. It will not raise `level`.
- **status:** `vendor-convention`: Cloudflare product convention, no standards-track spec
- **observes:** in order: (1) `<meta name="agent:endpoint">` in the HTML `<head>` of the scanned URL; (2) an `agent:` block in the YAML front-matter of `GET <url>` with `Accept: text/markdown`; (3) `GET /.well-known/search?q=about` with `Accept: text/markdown`. **Only (3) decides pass/fail**. (1) and (2) are reported as `details.advertised` / `details.markdownAdvertised`.
- **pass:** `/.well-known/search?q=…` → `200` and the scanner can tell it from an ordinary page: `Content-Type: text/markdown` and/or an `Accept-Query` response header, and/or a body starting `# Search results for: "<query>"`. Ship all three if you support `QUERY`. If you don't, ship the first and the third and leave out `Accept-Query`. Pass message: `"Site offers Search for Agents, advertised in …"`. Fail: `check.searchForAgents.notFound` with `details.httpStatus`. An endpoint that is not ready returns a real error status (e.g. `503` + `Retry-After`), never an HTML page.
- **advertisement (reported, not scored, ship anyway):** four meta tags `agent:instructions`, `agent:endpoint` (`https://$HOST/.well-known/search?q={query}`, where `{query}` is a literal placeholder), `agent:method` (`GET`), `agent:documentation`. The same four keys go under `agent:` in markdown front-matter when `markdownNegotiation` is implemented. The older key `search` is accepted in place of `endpoint`.
- **evidence_cmd:** `curl -si -H "Accept: text/markdown" "https://$HOST/.well-known/search?q=about" | sed -n '1,/^\r$/p;/^#/{p;q}'`
- **playbooks:** playbook-generic.md §19; playbook-nextjs-app-router.md §20
- source: isitagentready.com/.well-known/agent-skills/search-for-agents/SKILL.md (fetched 2026-11-30); live scans of developers.cloudflare.com (pass) and example.com (fail), 2026-11-30

### robotsTxtAiRules
- **scanner:** isitagentready
- **category:** botAccessControl
- **spec:** (robots.txt `User-agent` convention, no single RFC)
- **tier / weight:** none
- **status:** **`rfc`** — RFC 9309 (the syntax); the AI-crawler UA list is vendor convention
- **observes:** AI-crawler `User-agent` rules in robots.txt
- **pass:** explicit rules for AI bots — the reference site passes with gptbot, chatgpt-user, google-extended, perplexitybot, applebot-extended
- **evidence_cmd:** `curl -s https://$HOST/robots.txt | grep -iA2 gptbot`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:102-129`); playbook-generic.md §1
- source: evidence/scanner-docs.md:191,209

### contentSignals
- **scanner:** isitagentready
- **category:** botAccessControl
- **spec:** contentsignals.org; draft-romm-aipref-contentsignals
- **tier / weight:** none
- **status:** `vendor-convention` — `Content-Signal:` is Cloudflare's convention. Its only I-D, draft-romm-aipref-contentsignals-00, expired 2026-04-04 with no successor. The IETF AIPREF WG's own drafts (draft-ietf-aipref-vocab-08, -attach-05) define a different `Content-Usage` syntax, which does not satisfy this check, nor this check it
- **observes:** Content Signals policy line(s) in robots.txt
- **pass:** signals present
- **evidence_cmd:** `curl -s https://$HOST/robots.txt | grep -i content-signal`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:102-129`); playbook-generic.md §1
- source: evidence/scanner-docs.md:191,210

### webBotAuth
- **scanner:** isitagentready
- **category:** botAccessControl
- **spec:** IETF Web Bot Auth
- **tier / weight:** none
- **status:** **`ietf-wg-draft`** — draft-ietf-webbotauth-httpsig-protocol-01 (2026-10-29, WEBBOTAUTH WG), over RFC 9421; the key directory is now defined in it and `Signature-Agent` is a Structured-Field Dictionary
- **observes:** a Web Bot Auth directory
- **pass:** **informational only** — absence resolves to `neutral`, not `fail`. Reference site.org is currently neutral on this check.
- **evidence_cmd:** `curl -s https://$HOST/.well-known/http-message-signatures-directory`
- **playbooks:** none evidenced — non-blocking by design
- source: evidence/scanner-docs.md:191,211,296-299

### apiCatalog
- **scanner:** isitagentready
- **category:** discovery
- **spec:** RFC 9727 (`/.well-known/api-catalog`); RFC 9264 linkset
- **tier / weight:** none
- **status:** **`rfc`** — RFC 9727 api-catalog, RFC 9264 Linkset
- **observes:** `/.well-known/api-catalog`
- **pass:** catalog found with ≥1 API listed
- **evidence_cmd:** `curl -s https://$HOST/.well-known/api-catalog`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:447-473`); playbook-generic.md §5
- source: evidence/scanner-docs.md:191,212

### oauthDiscovery
- **scanner:** isitagentready
- **category:** discovery
- **spec:** RFC 8414; OIDC Discovery
- **tier / weight:** none
- **status:** **`rfc`** — RFC 8414 OAuth 2.0 Authorization Server Metadata
- **observes:** `/.well-known/oauth-authorization-server`
- **pass:** metadata found. **Currently failing on the reference site** — no OAuth surface exists; treated as an accepted gap, not a bug, because the site's auth.md documents an unauthenticated public API by design.
- **evidence_cmd:** `curl -s https://$HOST/.well-known/oauth-authorization-server`
- **playbooks:** none evidenced — accepted gap on the reference site
- source: evidence/scanner-docs.md:191,213,286-299

### oauthProtectedResource
- **scanner:** isitagentready
- **category:** discovery
- **spec:** RFC 9728
- **tier / weight:** none
- **status:** **`rfc`** — RFC 9728 OAuth 2.0 Protected Resource Metadata
- **observes:** `/.well-known/oauth-protected-resource`
- **pass:** metadata found. **Currently failing on the reference site**, same accepted-gap rationale as `oauthDiscovery`.
- **evidence_cmd:** `curl -s https://$HOST/.well-known/oauth-protected-resource`
- **playbooks:** none evidenced — accepted gap on the reference site
- source: evidence/scanner-docs.md:191,214,286-299

### authMd
- **scanner:** isitagentready
- **category:** discovery
- **spec:** workos.com/auth-md convention (github.com/workos/auth.md)
- **tier / weight:** none
- **status:** `vendor-convention` — auth.md (WorkOS) — its own repo calls it "a reference implementation"
- **observes:** `GET /auth.md` with `Accept: text/markdown, text/plain`
- **pass:** the file must exist **and contain agent-registration markers**. The exact marker list is server-side and NOT VERIFIED.
- **2026-09-01 caveat (do not skip this):** the live parser currently treats wording like "no registration required" as a **fail**, even when the file exists, returns `200`, and has the right `Content-Type`. Reference site.org is failing this exact way right now: "auth.md exists but does not describe agent registration," even though its shipped file's `## Registration` section literally says "No registration or API key is required." A file structured per the reference recipe's headings alone (`# auth.md`, `## Agent audience`, `## Registration`, `## Credential use`) is **not sufficient** if the registration section's wording doesn't read as describing a registration flow — treat this as a same-day regression against the reference recipe, not a fresh implementation, and confirm current parser behavior against a live scan before declaring this check fixed.
- **evidence_cmd:** `curl -s https://$HOST/auth.md`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:477-487`) — flagged as needing a wording update, not a from-scratch build; playbook-generic.md §4
- source: evidence/scanner-docs.md:191,215,286-299; specs/001-agent-remediation-skill/research.md:143-152 (D4); evidence/reference-branch-recipes.md:477-487

### mcpServerCard
- **scanner:** isitagentready
- **category:** discovery
- **spec:** SEP-2127 MCP Server Cards (Final, merged 2026-10-06); the scanner still cites SEP-1649
- **tier / weight:** none
- **status:** `consortium-spec` — MCP extension `io.modelcontextprotocol/server-card` (SEP-2127, Final). The path this scanner reads is the pre-SEP legacy one
- **observes:** `/.well-known/mcp/server-card.json`, `/.well-known/mcp/server-cards.json` or `/.well-known/mcp.json`
- **pass:** a valid card with `serverInfo.name` or a flat `name`
- **evidence_cmd:** `curl -s https://$HOST/.well-known/mcp/server-card.json`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:533-547`); playbook-generic.md §7
- **note:** serve the legacy file for this check **and** list the card in `/.well-known/ai-catalog.json` for the spec and for Ora's `mcp-server-card` (see `mcp-server` above).
- source: evidence/scanner-docs.md:191,216

### a2aAgentCard
- **scanner:** isitagentready
- **category:** discovery — excluded from the bundle's default "All Checks" preset (though observed running server-side on a bare scan anyway)
- **spec:** a2a-protocol.org
- **tier / weight:** none
- **status:** `consortium-spec` — A2A v1.0 (Agentic AI Foundation hosted project since 2026-08-17)
- **observes:** `/.well-known/agent-card.json`
- **pass:** `name`, `version` and `supportedInterfaces` present (scanner criterion, 2026-11-30); the v1.0 spec also requires `description`, `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills`. Also checks the AP2 extension. Reference site.org passes: "Reference site Marketplace Assistant" v1.0.0.
- **evidence_cmd:** `curl -s https://$HOST/.well-known/agent-card.json`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:516-530`); playbook-generic.md §7
- source: evidence/scanner-docs.md:191,195-200,217

### agentSkills
- **scanner:** isitagentready
- **category:** discovery
- **spec:** cloudflare/agent-skills-discovery-rfc; agentskills.io
- **tier / weight:** none
- **status:** `vendor-convention` — Agent Skills (agentskills.io) + Cloudflare agent-skills-discovery-rfc v0.2.0, "Status: Draft"
- **observes:** `/.well-known/agent-skills/index.json`
- **pass:** valid JSON index; detects spec version, counts skills, validates entries. Reference site.org passes: `skillCount 2`, `specVersion 0.2.0`, `v2ValidEntries true`.
- **evidence_cmd:** `curl -s https://$HOST/.well-known/agent-skills/index.json | python3 -m json.tool`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:490-513`); playbook-generic.md §6
- source: evidence/scanner-docs.md:191,218

### webMcp
- **scanner:** isitagentready
- **category:** discovery
- **spec:** webmachinelearning.github.io/webmcp
- **tier / weight:** none
- **status:** **`w3c-cg-draft`** — WebMCP, W3C Web Machine Learning Community Group — a CG Draft Report, not a WG deliverable
- **observes:** tools registered via `document.modelContext.registerTool()` (legacy `navigator.modelContext` still detected) or declared with `<form toolname tooldescription>`, at runtime (client-side JS API — not directly curl-observable)
- **pass:** tools exposed; the reference site passes with `search_reference_news`, `ask_reference`
- **evidence_cmd:** no reliable static probe — this check requires a JS-executing browser context; `curl -s https://$HOST/ | grep -o 'registerTool'` is only a weak static proxy for "the registration code shipped," not proof the tools actually register at runtime
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:533-547`); playbook-generic.md §7
- source: evidence/scanner-docs.md:191,219

### ard
- **scanner:** isitagentready
- **category:** discovery
- **spec:** agenticresourcediscovery.org; ards-project/ard-spec
- **tier / weight:** none
- **status:** `vendor-convention` — ARD v0.91, "Status: Proposal" (ards-project)
- **observes:** an ARD manifest via any of ARD's four discovery mechanisms
- **pass:** a manifest with `specVersion` and ≥1 valid entry. The scanner's fix text still names `/.well-known/ai-catalog.json`; ARD v0.91 itself names `/.well-known/ard.json`
- **evidence_cmd:** `curl -s https://$HOST/.well-known/ard.json; curl -s https://$HOST/.well-known/ai-catalog.json`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:447-473`); playbook-generic.md §5
- **note:** serve both `ard.json` and `ai-catalog.json` with the same entries — see `ai-catalog` above. The old "one manifest, two scanners" recipe no longer satisfies Ora's `ard-catalog`.
- source: evidence/scanner-docs.md:191,220

### x402
- **scanner:** isitagentready
- **category:** commerce — scored only when the scan detects e-commerce signals; `neutral` otherwise
- **spec:** x402.org; x402 v2 (x402-foundation/x402 `specs/x402-specification-v2.md`)
- **tier / weight:** none
- **status:** `consortium-spec` — x402 Foundation (Linux Foundation). `/.well-known/x402` comes only from draft-hawkins-x402-dns-discovery, an `individual-i-d`; the scanner does not read it
- **observes:** API routes answering HTTP 402 with valid x402 payment headers
- **pass:** a 402 with a base64 `PAYMENT-REQUIRED` header (`x402Version: 2`, `resource`, `accepts`)
- **evidence_cmd:** `curl -si <a known paid route> | grep -i '^payment-required'` — needs a paid URL from the user; there is no site-wide discovery file to probe
- **playbooks:** none — accepted-gap by design whenever `isCommerce: false`
- source: isitagentready.com/llms-full.txt (fetched 2026-11-30); ora.ai/api/checks 2026-11-30 (`x402-support`)

### mpp
- **scanner:** isitagentready
- **category:** commerce — scored only when e-commerce signals are detected
- **spec:** mpp.dev; draft-payment-discovery (paymentauth.org); draft-ryan-httpauth-payment
- **tier / weight:** none
- **status:** `individual-i-d` — draft-ryan-httpauth-payment, no WG adoption
- **observes:** `/openapi.json` with `x-payment-info` on payable operations (no `/.well-known/mpp` exists in any spec)
- **pass:** `x-payment-info` present on ≥1 payable operation. Accept the draft-00 single offer and the draft-01 `offers[]` array. Ora's `mpp-support` additionally wants a live `WWW-Authenticate: Payment` challenge on a 402
- **evidence_cmd:** `curl -s https://$HOST/openapi.json | jq '[.paths[][] | select(has("x-payment-info"))] | length'`
- **playbooks:** none — accepted-gap by design
- source: isitagentready.com/llms-full.txt (fetched 2026-11-30); ora.ai/api/checks 2026-11-30 (`mpp-support`)

### ucp
- **scanner:** isitagentready
- **category:** commerce — scored only when e-commerce signals are detected
- **spec:** ucp.dev
- **tier / weight:** none
- **status:** `consortium-spec` — UCP (Google-led governing council); the spec defines `/.well-known/ucp`
- **observes:** `/.well-known/ucp`
- **pass:** scanner text: "exists with protocol_version and services". The ucp.dev spec's fields are `ucp.version` (dated, e.g. `2026-08-25`), `ucp.services`, `ucp.payment_handlers`, plus top-level `keys[]`; Ora's `ucp-support` follows the spec. Build to ucp.dev. **Verified 2026-11-30:** spec-shaped Shopify profiles (www.allbirds.com, www.glossier.com: `ucp.version` `2026-08-25`, nested `services` / `payment_handlers`, no `protocol_version` or `endpoints`) pass, with details `{hasVersion: true, hasServices: false, hasCapabilities: false}`. The scanner reads the nested version but looks for top-level `services`/`capabilities`, so a dated `ucp.version` alone passes it
- **evidence_cmd:** `curl -s https://$HOST/.well-known/ucp | jq '{v: .ucp.version, services: (.ucp.services|keys?), handlers: (.ucp.payment_handlers|length?)}'`
- **playbooks:** none — accepted-gap by design
- source: isitagentready.com/llms-full.txt (fetched 2026-11-30); ucp.dev/specification/overview; ora.ai/api/checks 2026-11-30 (`ucp-support`)

### acp
- **scanner:** isitagentready
- **category:** commerce — scored only when e-commerce signals are detected
- **spec:** agenticcommerce.dev; ACP `rfcs/rfc.discovery.md`
- **tier / weight:** none
- **status:** `vendor-convention` — ACP (OpenAI + Stripe), beta; the discovery RFC is marked "Status: Proposal / Version: unreleased"
- **observes:** `/.well-known/acp.json` (renamed from `/.well-known/acp` on 2026-02-23)
- **pass:** `protocol.name`, `protocol.version`, `api_base_url`, `transports`, `capabilities.services` present
- **evidence_cmd:** `curl -s https://$HOST/.well-known/acp.json | jq '{protocol, api_base_url, transports, services: .capabilities.services}'`
- **playbooks:** none — accepted-gap by design
- source: isitagentready.com/llms-full.txt (fetched 2026-11-30); ora.ai/api/checks 2026-11-30 (`acp-support`)

### ap2
- **scanner:** isitagentready
- **category:** commerce — scored only when e-commerce signals are detected; excluded from the default preset like `a2aAgentCard`
- **spec:** ap2-protocol.org — an extension declared inside the A2A Agent Card
- **tier / weight:** none
- **status:** `consortium-spec` — AP2 v0.2, donated by Google to the FIDO Alliance (April 2026). No other site artifact exists
- **observes:** an AP2 extension, with role information, in `/.well-known/agent-card.json`
- **pass:** "A2A Agent Card includes an AP2 extension with role information" (merchant, shopper, …)
- **evidence_cmd:** `curl -s https://$HOST/.well-known/agent-card.json | jq '.capabilities.extensions // "absent"'` — the exact extension URI is NOT VERIFIED; read the scan's `message`
- **playbooks:** playbook-nextjs-app-router.md (`evidence/reference-branch-recipes.md:516-530`, only if commerce is ever declared); playbook-generic.md §7
- source: isitagentready.com/llms-full.txt (fetched 2026-11-30)

---

## Handling unknown checks

Both scanners evolve, and neither publishes a complete, stable catalog: this
file is an evidence-dated union, not a guarantee of completeness (D2,
`specs/001-agent-remediation-skill/research.md:120-133`). When a scan result
carries a check `id` that is not one of the `###` sections above:

1. **Look it up in the Ora catalog first.** One call, before you tell the user
   anything about the check:

   ```bash
   curl -s https://ora.ai/api/checks | jq '.checks[] | select(.id=="<check-id>")'
   ```

   A hit gives you `recommendation` (fix text), `maxScore` and `tier` (how heavy
   it is), `applicability` (whether it applies to this target at all) and
   `specUrl` (what standard, if any, it rests on). Report those as the catalog's
   words, attributed, with the fetch date. This is a lookup, not a licence to
   implement — the check stays `no-playbook` and step 5 still applies.

   A miss, or an unreachable catalog, falls through to step 2 unchanged.
   isitagentready has no equivalent endpoint; its unknown checks always fall
   through.
2. **Never guess a recipe silently.** Do not invent a check ID, a tier, a
   weight, or a pass criterion for anything the catalog did not answer.
3. **Surface the scanner's own text as-is** — its `details`/`recommendation`
   fields (is-agentic) or its check `message`/`evidence[]` entries
   (isitagentready) — instead of fabricating guidance.
4. **Mark it `no-playbook`** in the scope/plan output so it is visibly
   distinct from checks this file does cover — including when step 1 found it.
   A catalog hit supplies fix text; it does not supply the observed evidence,
   the target's file layout, or the user's decision.
5. **Confirm the approach with the user** before implementing a fix for it,
   per the skill-interface contract's audit-skill interop rule
   (`specs/001-agent-remediation-skill/contracts/skill-interface.md:60-63`).
6. Afterwards, feed the new check back as a candidate addition to this file
   (and, where relevant, to the `agent-readiness-audit` skill's own
   inventory) rather than forking a private, undocumented taxonomy.

**Weights and tiers are never hardcoded**, for known or unknown checks alike
(D1, `specs/001-agent-remediation-skill/research.md:106-118`). is-agentic's
`tier`/`weight` come from that scan's own `issues[].tier` and
`score_breakdown` at run time; isitagentready has no tier/weight concept at
all — only `pass`/`fail`/`neutral` per check, read from that scan's `checks`
object.
