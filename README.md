# Pantheon

A six-member AI **review pantheon** that critiques research, plans, or code before it ships.
Built as a [Claude Skill](https://code.claude.com/docs/en/skills) — also compatible with any agent
that supports the `SKILL.md` standard.

Each member reviews in an **isolated sub-agent** so their reasoning can't contaminate each other's.
The Pantheon then surfaces disagreements, resolves them on merits (calibrated to how much the project
actually matters), and converges on a single verdict — with a mandatory dissent log so you can tell
a real consensus from a polite one.

## The Pantheon

| Member | Role | Lens |
|---|---|---|
| **Athena** | Chief Architect | Minimal code, reuse over rebuild, free(-ish) solutions |
| **Ares** | Security Engineer | Adversarial — the natural enemy of "bare-minimum YAGNI" |
| **Hera** | Chief Product Officer | Non-technical: user value, scope, real problem-fit |
| **Hephaestus** | Tech Lead | Ground truth of the built artifact; arbitrates Athena vs. Ares |
| **Hermes** | User / QA | Accidental misuse, footguns, recovery paths |
| **Apollo** | Research Reviewer | Truth of claims — real sources, sound reasoning vs. plausible-sounding |

Athena and Ares are deliberately opposed (minimal-and-cheap vs. hardened); Hephaestus breaks their
ties on what's actually **true and reachable** for the project's stakes. A `throwaway` script is not
held to the same bar as a `production` service — over-hardening a side-project is itself flagged as
a failure.

## How it works

```
┌─ PASS (max 2) ──────────────────────────────────────────────┐
│  1. INDEPENDENT REVIEW  → 6 sub-agents, parallel, isolated   │
│  2. CLASH DETECTION     → 1 sub-agent reconciles findings    │
│  3. RESOLUTION          → 1 sub-agent per clash, parallel    │
│  4. RE-REVIEW CHECK     → converged, or loop once more?      │
└──────────────────────────────────────────────────────────────┘
                        ↓  FINAL VERDICT + dissent log
```

The full protocol lives in [`SKILL.md`](./skills/pantheon/SKILL.md); each member's brief is in
[`agents/`](./skills/pantheon/agents).

## Individual triggers

Sometimes you don't want the whole Pantheon — you want one lens, fast. Four members are also exposed
as standalone slash commands that skip the clash/reconcile/resolve machinery:

| Command | What it does |
|---|---|
| `/pantheon:ares [target]` | Solo adversarial **security** review |
| `/pantheon:hermes [target]` | Solo **accidental-misuse / footgun** (QA) review |
| `/pantheon:apollo [target]` | Solo **claim-truth / source** review (research & plans) |
| `/pantheon:athena [review\|lite\|full\|ultra\|off]` | **Minimalism** — one-shot review, or a standing "least code that works" mode |

> Installed-plugin commands are namespaced, so the canonical form is `/pantheon:ares` (your client
> may also accept bare `/ares` when it's unambiguous).

Each `[target]` defaults to your current working changes if omitted — **including untracked files**
(the commands use `git status`, not just `git diff`, so a brand-new file you just wrote isn't silently
skipped). If there's nothing to review, the command asks rather than guessing. The three reviewers run
in an isolated sub-agent and return a single-lens verdict.

**Hera and Hephaestus have no solo command, for different reasons.** Hephaestus's whole job is
*arbitrating* between the other members — with no one to arbitrate, he has nothing to do. Hera judges
product-fit against the trade-offs the others surface, so solo she'd be guessing at a verdict the
Pantheon is meant to inform. Both are only meaningful with the full Pantheon's context.

**A solo lens has no counterbalance.** That's the point — it's fast — but it's also the risk: `/ares`
alone will happily tell you to gold-plate, and `/athena` alone to delete a safeguard, with no opposing
member to check it. **When the call is contested or high-stakes, run the full Pantheon** (the
`pantheon` skill); each solo command says as much when it finishes.

**Athena is special.** Inspired by the [ponytail](https://github.com/DietrichGebert/ponytail) skill
("the laziest senior dev in the room"), `/pantheon:athena` does **two different jobs** — keep them
straight:

- **`review`** (default) — a one-shot minimalism review of your changes: what to delete, reuse, or
  collapse. Nothing changes afterward.
- **`lite` / `full` / `ultra`** — flips a **persistent switch** that shapes how the assistant writes
  code from then on (a stakes-calibrated "least code that works" decision ladder), and offers to
  persist the guardrail to your project `CLAUDE.md`. It's **session-only** until you persist it, and
  stays on until `/pantheon:athena off`. The guardrails it keeps — *no lazy-simplifying security,
  validation, error handling, or accessibility* — come from ponytail itself; Pantheon's addition is
  the **stakes-tier calibration** (and an `ultra`-on-production safety pause).

## Install

### Claude Code — one-click plugin (recommended)

Pantheon ships as a Claude Code plugin. Add the marketplace, then install:

```text
/plugin marketplace add the-cybersapien/pantheon
/plugin install pantheon@pantheon
```

Then just ask for a review (see [Usage](#usage)). To confirm it loaded, type `/` and look for the
skill in the menu, or run `/plugin`.

### Claude Code — manual skill (no plugins)

Prefer a plain skill? Copy the skill folder into your skills directory:

```bash
git clone https://github.com/the-cybersapien/pantheon /tmp/pantheon \
  && cp -r /tmp/pantheon/skills/pantheon ~/.claude/skills/pantheon \
  && rm -rf /tmp/pantheon
```

Use `~/.claude/skills/` to enable it everywhere, or `<project>/.claude/skills/` for a single repo.

### Other SKILL.md-compatible agents

Pantheon follows the [Agent Skills](https://code.claude.com/docs/en/skills) `SKILL.md` standard.
Drop the `skills/pantheon` folder wherever your agent loads skills from (check your agent's docs for
the exact path and packaging).

> **Sub-agents power the full workflow.** On surfaces without sub-agents, the skill falls back to a
> sequential "degraded mode" that keeps the same structure with manual isolation.

## Usage

Point the skill at the work and let it run:

> "Have the Pantheon review this PR before I merge."
> "Pantheon review on my retrieval design doc — it's a side-project."
> "Tear this research apart properly."

If you don't state the stakes (`throwaway` / `side-project` / `production`), it infers and tells you
its assumption so you can correct it.

## License

MIT — see [LICENSE](./LICENSE).
