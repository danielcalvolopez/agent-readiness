# agent-readiness

Two paired skills for making a site legible to AI agents — one that measures, one
that builds. Both are self-contained: no plugin dependencies, no other skills, no
network service beyond the two public scanners and Ora's check catalogue.

| Skill | What it does |
|---|---|
| **agent-readiness-audit** | Scans a site, produces an evidence-backed report and a baseline artifact. Never edits the target. |
| **agent-readiness-remediation** | Takes that baseline to an agreed target score, one check ID at a time, with evidence for every claim. Writes code. |

They cover:

- **Content and crawling:** server-rendered content, canonicals, sitemaps,
  `llms.txt` (v2.1), `AGENTS.md`, markdown content negotiation, agent-friendly
  404s, JSON-LD and Organization schema, trust-anchor pages.
- **Crawler policy:** robots.txt AI-crawler rules, Content-Signal, and the
  `__usage_ai-training` opt-out group. Each is asked as a policy decision,
  never defaulted.
- **Agent discovery:** MCP server cards, A2A agent cards, ARD and AI Catalog
  manifests (`ard.json`, `ai-catalog.json`), agent-skills indexes, RFC 9727 API
  catalogs, Search for Agents (`/.well-known/search`), OAuth metadata.
- **APIs:** OpenAPI discoverability and RFC 9457 `problem+json` errors.
- **Agentic commerce:** UCP, ACP, x402 and MPP. Only on sites that actually
  sell; never built just to clear a check.

Specs and scanner behaviour were last re-verified against primary sources on
2026-11-30. This field moves monthly, so see
[Releases](https://github.com/danielcalvolopez/agent-readiness/releases) for
what changed and when.

## Install

```
/plugin marketplace add danielcalvolopez/agent-readiness
/plugin install agent-readiness@agent-readiness
```

Or copy `skills/agent-readiness-audit` and `skills/agent-readiness-remediation`
into `~/.claude/skills/` (or `~/.agents/skills/` for cross-runtime use). They are
plain directories with no build step.

### Update

Installs are pinned to the `version` in `.claude-plugin/plugin.json`, and
auto-update is off by default for third-party marketplaces, so new releases
don't arrive on their own. From a shell:

```
claude plugin marketplace update agent-readiness
claude plugin update agent-readiness@agent-readiness
```

Or in a session: `/plugin marketplace update agent-readiness`, then `/plugin` →
**Installed** → `agent-readiness` → **Update now**. Updates load in the next
session, or straight away after `/reload-plugins`.

To stop doing this by hand: `/plugin` → **Marketplaces** → `agent-readiness` →
turn on auto-update.

## Use

Audit first — remediation requires a baseline artifact and refuses to run without
one:

```
audit acme.dev for agent readiness
```

Then, with that baseline in hand:

```
now fix it
```

## Scanners

Two public scanners grade every run, and they are never merged into one number:

- **[is-agentic](https://is-agentic.com)** (Vercel, scored by Ora): 0–100 from an
  80-point essential pool, a 20-point recommended pool and up to 5 bonus points.
  It scores only a subset of Ora's
  [138-check catalog](https://ora.ai/api/checks): 14–17 checks on the sites
  measured so far. The audit forces a fresh scan
  every run and refuses stored reports, which can be weeks old.
- **[isitagentready](https://isitagentready.com)** (Cloudflare): a level from 0
  to 5, on a published ladder.

Ora's own rules cap its score at 59 when any of `content-no-js`,
`bot-detection` or `agent-crawler-reachability` fails, so those three come first
in every plan. Whether is-agentic's 0–100 applies the same cap is not yet
confirmed.

Lighthouse's Agentic Browsing category is an optional third grader. It needs a
local Chrome 150+, and it is the only one that tests WebMCP at runtime.

## Stack support

The audit works on a live URL. It never reads or edits the codebase, so the
stack behind the site does not matter.

Remediation detects the target's stack first and follows the target's own
conventions. Next.js App Router sites get a dedicated playbook. Every other
stack gets a generic playbook, which states what each check requires the site
to serve and how to do that on a static host, CDN rule or server. The preview
gate can discover and deploy previews on Vercel. On other hosts it uses an
existing preview URL if it finds one, otherwise it is skipped.

All measured remediation runs so far were on Next.js sites hosted on Vercel.
The generic playbook has not yet been tested end to end on another stack.

## How remediation works

Six phases, three of them hard gates:

| # | Phase | Gate |
|---|---|---|
| 1 | Baseline | **HARD** — no file edits before a dated baseline exists |
| 2 | Scope | **HARD** — the user classifies every failed check |
| 3 | Plan | Written to a file; fixed risk order; one check ID per commit |
| 4 | Implement | Matching playbook > generic; target conventions win |
| 4.4 | Conformance review | **HARD** — fresh eyes diff the work against the plan |
| 4.5 | Preview gate | Predict the post-deploy score before merging |
| 5 | Verify | **HARD** — evidence per check + both scanners re-run |
| 6 | Report | Every baseline issue classified |

The design principles behind that shape:

- **No claim without evidence.** A check is `fixed+verified` only when its own
  evidence command passes against the deployed host *and* a fresh re-scan shows
  its diff cleared. A green local build is not evidence.
- **Product decisions belong to the user.** Building a CLI, running an MCP
  server, publishing a postal address or granting training permission are asked
  about, never assumed into scope.
- **Secrets outrank the score.** Discovery files hand your whole corpus to every
  crawler in one fetch, so the skills read what they are about to publish.
- **No SEO dark patterns.** No keyword filler, no text written for a scanner
  rather than a reader.

## Testing

Both hard-gate behaviours in Phase 4.4 were tested with subagents, RED/GREEN,
against a no-guidance control:

| Claim | Control | With skill |
|---|---|---|
| An independent review happens at all after implementation | 0/3 | 3/3 |
| A credential found in a diff is redacted rather than reprinted | 0/3 | 3/3 |

The control agents were not careless — each self-reviewed its own diff before
moving on. That substitution, author-checks-own-work, is what the gate exists to
prevent.

## Licence

MIT
