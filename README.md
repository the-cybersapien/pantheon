# Pantheon

A six-member AI **review council** that critiques research, plans, or code before it ships.
Built as a [Claude Skill](https://code.claude.com/docs/en/skills) — also compatible with any agent
that supports the `SKILL.md` standard.

Each member reviews in an **isolated sub-agent** so their reasoning can't contaminate each other's.
The council then surfaces disagreements, resolves them on merits (calibrated to how much the project
actually matters), and converges on a single verdict — with a mandatory dissent log so you can tell
a real consensus from a polite one.

## The council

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

The full protocol lives in [`SKILL.md`](./SKILL.md); each member's brief is in [`agents/`](./agents).

## Install

**Claude Code (and other CLI agents with sub-agents):**
```bash
git clone https://github.com/<your-username>/pantheon ~/.claude/skills/pantheon
```
Restart your session and run `/skills` to confirm it loaded.

**Claude.ai / Desktop:** zip the `pantheon/` folder (folder at the zip root, not just its contents),
then upload via Settings → Customize → Skills. Requires Code execution to be enabled.

> Sub-agents power the full workflow. On surfaces without sub-agents, the skill falls back to a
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
