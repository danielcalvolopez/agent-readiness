# Scanner APIs and scoring — agent-readiness-audit

Loaded at step 2. Both scanners' request shapes, response fields, cache
behaviour and scoring models. Evidence dates are per section; on mismatch, live
scanner output wins over this file.

## 2a. is-agentic (Vercel, powered by Ora)

The scorer most people are actually being graded on. Free, read-only, no key.

```bash
# The only supported way to get a report in this skill: forced scan + freshness gate
python3 "$SKILL_DIR/scripts/isagentic_scan.py" https://example.com > isagentic.json
```

**Neither the report API nor the CLI will rescan a host that already has a
report.** Both serve the last stored snapshot with no age limit. The docs'
"refresh when older than 6 hours" does not hold: on 2026-09-21
`npx is-agentic www.alkimi.org --json` returned `scanned_at`
`2026-08-28T11:34:46Z`, and a forced scan of the same site moved the score from
98 to 60.

What forces a scan is the SSE stream behind the report page's "Rescan" button:
`GET /api/scan/stream?target=<url-encoded>&force=1` (`Accept:
text/event-stream`). Wait for the `scan_complete` event (≈20 s); its
`result.scannedAt` is the new scan time. `GET /api/v1/report` catches up about
5 minutes later (measured 2026-09-21: forced 10:43:51, visible 10:48:57).
`scripts/isagentic_scan.py` does all of this and refuses stale output. The
endpoint is undocumented. If it breaks, the script exits non-zero: report
is-agentic as `not_verified`, never as the cached number.

- Rate limit: 120 req / 60 s per IP. Errors are RFC 9457 `application/problem+json`
  with a stable `code`.
- **`report_not_found` (404) is the expected outcome for most non-apex hosts**, not an
  edge case. Reports are per-host: `example.com` having a score tells you nothing about
  `docs.example.com`. If no report exists, say so plainly — never infer a score from
  the apex. The forced-scan script creates one.
- The `issues[]` array contains **only failed and partial checks** (that is the schema's
  `result` enum). A check's absence means it passed *or* was excluded — you cannot tell
  which, and you cannot enumerate passing checks from the API.
- Response fields: `score`, `score_label`, `scanned_at`, `eligible_checks`,
  `score_breakdown` (`essential` / `recommended` / `bonus`, each with
  `earned`/`available`/`passing`/`total`), and `issues[]` with
  `id`, `name`, `tier`, `result` (`failed` | `partial`), `details`, `recommendation`.
- A score can move because the site changed *or* because the methodology
  changed. Always quote `scanned_at`, and it must fall inside this run.
- Also available as an MCP server at `https://is-agentic.com/mcp`
  (`is_agentic_get_report`, `is_agentic_get_methodology`, `is_agentic_get_developer_docs`).

**Fetch the check catalog too, every run.** Ora publishes it; is-agentic's
report API does not:

```bash
curl -s https://ora.ai/api/checks    # 200, no key. 138 checks as of 2026-11-30 (contractVersion 1.42.0)
curl -s https://ora.ai/api/ranker/releases/3/rules   # scoring formula; store its rulesHash
```

Store the raw body in the baseline artifact's `ora_catalog` (step 5a) and diff
it against the last stored snapshot (or, on a first run, the dated one in
`agent-readiness-remediation/references/snapshots/`). It answers three things the report API
cannot: the fix text and weight for a check ID you have no contract for, which
checks are `applicability`-excluded for this target, and — via `specUrl` —
whether a check rests on a real spec or is a scanner opinion. A catalog diff
means the scorer moved, which is a different event from the site regressing;
you can only tell them apart if you kept both.

Field guide and the tier warning: `agent-readiness-remediation/references/check-contracts.md`,
"The Ora catalog". The catalog's `tier` is Ora's own and is **not** the tier
is-agentic scores with — that stays runtime data from `issues[].tier`.

## 2b. isitagentready.com

One call, no cache, ~30 s. It always scans fresh — there is no "fetch the last
report" endpoint and no cache window to wait out.

```bash
curl -s -X POST https://isitagentready.com/api/scan \
     -H 'content-type: application/json' \
     -d '{"url":"https://example.com"}'
```

It scores a **level**, not a percentage: `level` (int), `levelName`,
`nextLevel: {target, name, requirements[]}`. Per-check results live under
`checks.<category>.<checkId>` across five categories — `discoverability`,
`contentAccessibility`, `botAccessControl`, `discovery`, `commerce` — 24 checks
total as of 2026-11-30 (`contentAccessibility` gained `searchForAgents`,
`discovery` gained `personalAgentProtocol`). Each check is `pass` / `fail` / `neutral` /
`unableToCheck`; **`neutral` is excluded from the denominator**, `unableToCheck`
is reported as not verified (never as a fail), and there are no tiers and no weights. `searchForAgents` is
informational per the scanner's own skill: it can `fail` without moving `level`.

`isCommerce` (bool) and `commerceSignals[]` decide whether the `commerce`
category counts at all. On a site with no commerce surface it never does —
report those five checks as not-applicable, never as failures.

Its methodology is published at <https://isitagentready.com/llms-full.txt>:
per-check pass criteria and the L1–L5 level ladder (copied into
`check-contracts.md`, isitagentready intro). The docs show snake_case fields;
the live API returns camelCase, so parse the live response.

> The two scanners disagree about the same site on purpose. is-agentic
> re-buckets Ora's tiers — measured 2026-09-04, Ora calls
> `markdown-negotiation-vary` recommended/maxScore 1 and `trust-anchors`
> required, while is-agentic reported them as essential and recommended
> respectively. Never reconcile them into one number. Report both, diff both.

---

## Scoring model (Is Agentic / Ora)

| Tier | Pool | Behaviour |
|---|---|---|
| essential | 80 | shared, weighted |
| recommended | 20 | shared, weighted |
| bonus | +5 max | additive only; absence never subtracts |

Not-applicable checks are **excluded**, not failed — API/OAuth/MCP/GraphQL/commerce
checks activate only when that surface is positively identified, so a marketing site
is not punished for having no API. Partial results earn proportional credit.

Ora's four layers (weights): Discovery 20, Access 30, Usability 40, Payments 10.
Catalog counts 2026-11-30: discovery 14, access 40, usability 79, payments 5 = 138.
`emerging` checks are excluded from numerator and denominator.

**Score gate (Ora's score):** if `agent-crawler-reachability`, `bot-detection` or
`content-no-js` fails, Ora's score is capped at **59** (Ora rules v3, published
2026-11-10): a gated site stays a C at best on Ora, whatever else passes. Whether
is-agentic's 80/20/+5 score applies the same cap is **unconfirmed** — no scan yet
has had one of the three fail outright (example.com scored 54 with `content-no-js`
only partial). Say so in the report whenever one of the three fails, and attribute
the cap to Ora.

Grades: A+ 95–100, A 86–94, B 70–85, C 48–69, D 28–47, F 0–27. The published bands are
integers with gaps between them; the API returns fractional scores. Round half-up to
the nearest integer before assigning a letter, and quote the unrounded score alongside
it — a 47.5 is a D that rounds into C, and someone will notice.

---
