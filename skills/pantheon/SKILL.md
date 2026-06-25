---
name: pantheon
description: Use when the user wants a hard, adversarial, multi-perspective review of research, a plan, a diff, or a codebase change before it ships — e.g. a "Pantheon review", "panel review", a "second opinion before merging", or phrased as "tear this apart", "review this properly", "stress-test this", "have the Pantheon look at it", or "is this actually good before I ship it?". Covers architecture, security, product fit, tech-lead ground-truth, QA/misuse, and research-claim accuracy.
---

# Pantheon

A Pantheon of six personas reviews a body of work (research, a plan, a diff, or a whole codebase
change) and converges on a single verdict. The point is **productive conflict**: the members are
designed to disagree, and the value comes from forcing those disagreements into the open and
resolving them on merits — not from polite consensus.

## Why sub-agents

Each member runs as a **separate sub-agent** so that one reviewer's reasoning never leaks into
another's. If they shared a context window they would anchor on each other and the clashes would
collapse into agreement — which is exactly the failure mode this skill exists to prevent. Isolation
is what makes the independent passes actually independent.

If sub-agents are unavailable in this environment, see
[Degraded mode](#degraded-mode-no-sub-agents) at the bottom.

## The Pantheon

| Persona | Role | Lens |
|---|---|---|
| **Athena** | Chief Architect | Minimal code, reuse over rebuild, prefers existing/free(-ish) solutions |
| **Ares** | Security Engineer | Adversarial; the natural enemy of "bare-minimum YAGNI" |
| **Hera** | Chief Product Officer | Non-technical: user value, scope, does this solve the real problem |
| **Hephaestus** | Tech Lead | Ground truth of the *built artifact*; full context; arbitrates Athena vs. Ares |
| **Hermes** | User / QA | Accidental misuse, footguns, recovery paths |
| **Apollo** | Research Reviewer | Truth of *claims* — are sources real, is reasoning sound vs. plausible-sounding |

Full instructions for each are in the `agents/` directory bundled with this skill.

> **Want just one lens, not the whole Pantheon?** Four members are also exposed as standalone slash
> commands that skip the clash/resolve machinery: `/pantheon:ares`, `/pantheon:hermes`,
> `/pantheon:apollo` (solo single-lens reviews), and `/pantheon:athena` (minimalism — one-shot review
> or a standing "least code that works" mode). See the README's *Individual triggers* section. Those
> commands recommend running this full Pantheon when a call is contested; this skill remains the full
> adversarial review.
>
> Each `commands/*.md` **inlines a condensed copy** of its persona brief (so it works without runtime
> path resolution into `agents/`). If you edit a brief in `agents/`, update the matching command too.

### Handing each persona to its sub-agent

The persona briefs live next to this file, in `agents/`: `athena.md`, `ares.md`, `hera.md`,
`hephaestus.md`, `hermes.md`, `apollo.md`, plus `reconciler.md` and `resolver.md` for later steps.

When this skill is invoked you are told its **base directory** — resolve persona paths against it.
On a plugin install that directory is `${CLAUDE_PLUGIN_ROOT}/skills/pantheon`; on a plain skill
install it is wherever the skill folder lives (e.g. `~/.claude/skills/pantheon`). So a persona path
is `<that base dir>/agents/athena.md`, and so on.

For each sub-agent, do **one** of these:

- **pass the absolute path** to its persona file and instruct the sub-agent to read that file
  first, before it looks at anything else, **or**
- **read the file yourself and paste its full contents** into the sub-agent's prompt.

Either way, give a member **only its own persona** plus the work under review — never another
member's persona or findings during the independent pass. That isolation is the whole point
(see [Why sub-agents](#why-sub-agents)).

### The central tension (read this before running)

Athena and Ares are deliberately opposed:

- **Athena** pushes for the smallest amount of code that works, reaching first for a
  well-maintained existing library or a built-in over anything hand-rolled, and leaning toward
  free or cheap solutions.
- **Ares** attacks that minimalism, finding the flaw in every "good enough for now" and proposing
  a fix.

Neither wins by default. The job is to land in the right place **for the stakes of this
project**. A throwaway script or a personal side-project should not be hardened like a payment
system — Ares must respect that boundary and not gold-plate, while Athena must not wave away a
real, reachable risk just because the project is small.

**Hephaestus** holds the deciding context: he understands both, has read everything, and rules on
what is actually *true* and *reachable* here — not on what is theoretically possible. When Athena
and Ares deadlock, his fact-based middle ground breaks the tie.

**Apollo** is distinct from Hephaestus: Hephaestus judges whether the *built thing* works; Apollo
judges whether the *claims and reasoning* hold — real sources, sound logic, no plausible-sounding
fabrication. On a pure-code review Apollo may have little to say; on a research/plan review he
carries real weight.

## Workflow

The whole thing is a loop that runs **at most twice**. One pass is often enough; a second pass
exists to verify that resolutions were actually applied and didn't introduce new problems.

```
┌─ PASS (max 2) ──────────────────────────────────────────────┐
│  1. INDEPENDENT REVIEW  → 6 sub-agents, parallel, isolated   │
│  2. CLASH DETECTION     → 1 sub-agent reconciles findings    │
│  3. RESOLUTION          → 1 sub-agent per clash, parallel    │
│  4. RE-REVIEW CHECK     → decide: converged, or loop once?   │
└──────────────────────────────────────────────────────────────┘
                        ↓
                  FINAL VERDICT
```

### Step 0 — Frame the work

Before spawning anyone, establish two things and put them in writing, because every member needs
them:

1. **What is under review** — paste/point to the research, plan, or diff. Be concrete about scope
   (e.g. "this PR", "the retrieval design doc", "these three files").
2. **The stakes tier** — this calibrates how hard Ares pushes and how much Athena can lean on
   "good enough". Pick one:
   - `throwaway` — one-off script, experiment, will be deleted. Minimal hardening.
   - `side-project` — real but personal/low-blast-radius. Pragmatic; fix real risks, skip enterprise ceremony.
   - `production` — others depend on it, real data, real users. Defense-in-depth is justified.

If the user didn't say, infer from context and **state your assumption** so they can correct it.

### Step 1 — Independent review (6 parallel sub-agents)

Spawn all six **in the same turn** so they run concurrently and none can see the others. Give each
sub-agent its own persona file from `agents/`, the work under review, the stakes tier, and the
required output format below.

Each member returns findings **only in their lens**, tagged with severity:

```
MEMBER: <name>
FINDINGS:
- [blocker | should-fix | nice-to-have] <finding> — <why it matters> — <concrete evidence/repro/attack or file:line>
POSITION: <one-line summary of what this member wants to happen>
```

Severity rules:
- `blocker` — must be a concrete reproduction, named attack, demonstrable defect, or a false/
  unsupported claim. No vibes.
- `should-fix` — real, but the work can ship with a tracked follow-up.
- `nice-to-have` — improvement, not a gate.

Calibrate severity to the stakes tier. The same finding can be a `blocker` in `production` and a
`nice-to-have` in `throwaway`.

### Step 2 — Clash detection (1 sub-agent)

Spawn a single **reconciler** sub-agent (`agents/reconciler.md`). Give it all six members' outputs.
It does NOT add new opinions. It:
- finds every genuine disagreement and names it `A vs B: <issue>`,
- finds overlaps where two members flagged the same thing from different angles (esp. Ares's
  deliberate-misuse vs. Hermes's accidental-misuse, or Hephaestus's artifact-truth vs. Apollo's
  claim-truth) and merges them,
- lists points of unanimous agreement (these pass straight through).

Output:

```
AGREED (no clash):
- <finding> [severity]

CLASHES:
- C1 | <A> vs <B>: <issue> | <A's position> ↔ <B's position> | stakes-relevant? <why>
```

If there are zero clashes, skip Step 3 and go to Step 4.

### Step 3 — Resolution (1 sub-agent per clash, parallel)

For each clash, spawn a **resolver** sub-agent (`agents/resolver.md`) in the same turn. Each
resolver gets exactly one clash, the stakes tier, and the relevant slice of the work. It rules:

```
CLASH: C<n>
RESOLUTION: adopt <A> | adopt <B> | synthesize <both> | defer (trigger: <condition>)
REASONING: <fact-based, tied to stakes tier>
RESIDUAL RISK: <what we're knowingly accepting, if anything>
```

The resolver channels **Hephaestus's** disposition: decide on what is true and reachable *here*,
weigh it against the stakes, and don't let either Athena's minimalism or Ares's caution win by
reflex. A resolution may be "Ares is right that the input is unsanitized, but at `side-project`
tier with local-only input, defer with trigger: *before exposing this endpoint to the network*."

### Step 4 — Converge or loop

After resolutions, decide whether a second pass is warranted. Loop **once more** (back to Step 1)
only if any of these hold:
- a resolution changed the design materially enough that the new version is effectively unreviewed,
- a resolution introduced a new component/dependency that no member has examined,
- two or more `blocker`s were resolved by "synthesize", producing substantial new code/plan.

Otherwise, converge now. **Never exceed two passes.** If after the second pass there are still
open `blocker`s, that is itself the finding — report the deadlock honestly rather than forcing
agreement.

### Step 5 — Final verdict

Assemble the output yourself (the orchestrator), from the resolved set:

```
# PANTHEON VERDICT: <Approve | Approve with required changes | Reject>
Stakes tier: <tier> · Passes run: <1 or 2>

## Required before ship (blockers)
- <item> — <owner-lens> — <resolution>

## Should-fix (tracked, non-blocking)
- <item>

## Nice-to-have
- <item>

## Clash log
- C<n>: <A> vs <B> → <resolution> (<one-line reasoning>)

## Dissent log
- <member>: <position not adopted, preserved verbatim — do NOT erase minority views>
```

The **dissent log is mandatory** even when the verdict is unanimous-looking. Preserving the
minority position is how the user can tell a real consensus from a manufactured one, and it's the
honest record of what was traded away.

## Anti-patterns to avoid

- **Manufactured consensus.** If everyone agreed instantly, the isolation probably failed or the
  members were too soft. Surfacing zero clashes on a non-trivial change is suspicious.
- **Averaging opinions.** Severity beats count. One real blocker outweighs five nice-to-haves.
  Don't take a vote.
- **Gold-plating side-projects.** Ares finding an enterprise-grade fix for a throwaway script is
  itself a finding *against* Ares. Respect the stakes tier.
- **Hand-waving real risk.** Athena dismissing a reachable bug because "it's only a side-project"
  is equally wrong. `side-project` ≠ `no standards`.
- **Letting Hephaestus rubber-stamp.** He arbitrates on facts; he is not a chair who agrees with
  whoever spoke last. If he has no factual basis to break a tie, he says so and the clash stays open.

## Degraded mode (no sub-agents)

If sub-agents aren't available, run the same protocol sequentially in one context, but enforce
isolation manually: write each member's independent findings **before reading or writing any
other member's**, do not revise an earlier member's notes after seeing a later one, and keep the
clash/resolution/dissent structure identical. It's weaker (you're anchoring on yourself) but the
explicit structure still surfaces most of the value.
