---
name: subagents
description: "Delegate work to subagents: when to spawn, how to write spawn prompts, and the failure modes that burn tokens. Use for any delegation — single one-off task or parallel fan-out. Harness-agnostic."
---

# Subagents

## Pick the delegation surface first

Ask what layer this environment actually uses before spawning:

- **Paseo profiles configured?** (`paseo_list_profiles`) — that is the intended path. Materialize the profile matching the work (e.g. one whose notes say "for all subagent work") into `create_agent`: provider = `profile.provider/profile.model`, copy `modeId` / `thinkingOptionId` / `featureValues` into `settings`. Never guess provider/model when profiles exist.
  - On this machine the standing override is provider `pi` with an `opencode-go/` model: `pi/opencode-go/deepseek-v4.1-flash`, thinking `high`, no `modeId`. "Same model as this session" = `pi/$PI_PROVIDER/$PI_MODEL`. See the paseo skill.
  - A launch that errors in ~2s with `Invalid credential` is a wrong provider/model pair, not a failed task. `opencode` is not `opencode-go`.
- **Harness-native tool** (`subagent`, Task, etc.) — only when Paseo is unavailable inside that environment.
- Say which surface you chose. If a spawn fails with "requires X", switch surfaces — do not retry.

## When to spawn

- Only when the user asks or the task is genuinely parallel/large. If it is 2 lines, do it yourself.
- Scope first: read the target files yourself, propose the slice (how many agents, which files), get approval before fan-out.
- Read-only investigators share the checkout; parallel writers need isolation (worktrees) or disjoint folders plus a forbidden-files list. For parallel builds in one checkout, give each agent its own `CARGO_TARGET_DIR` (or language equivalent) so they do not serialize on one lock.

## Spawn prompts

Subagents start blank. Every prompt carries: exact file paths, constraints (no commit/push, repo conventions), the expected output and where to write it, and the verification command (per-package, never root-level). Pre-bake discovery yourself — verified paths and excerpts — so agents judge instead of rediscovering.

Always set model AND thinking explicitly; never inherit silently.

## Fire-and-forget

The spawn returns an acknowledgement, not results. After spawning: end turn or do other work. NEVER poll status, sleep, tail logs, or list agents to "check". Results arrive as notifications. Never fabricate results after spawning.

## Kill and correction rules

- **Denial/retry loops are the top token-burner.** Same tool call retried verbatim even once is a red flag; twice, kill it, fix the prompt (name the exact tools it has), respawn.
- **Spot-check steer-backs before trusting them.** Detailed report + zero tool calls = fabricated. One query shape repeated + confident conclusions = wrong premise. Verify one concrete claim against reality.
- **"Pre-existing failure" must be proven** against HEAD (`git show HEAD:<path>` / stash + rerun). No baseline, no dismissal.
- Steer running agents via messaging, never by resuming (resume on a live agent spawns a competing copy). Resume is for dead sessions only.

## Planner gate

Every plan-producing agent gets this verbatim:

> Before returning the plan, symbol-trace every prescription: for each value a downstream step references (enum member, sentinel, field name, file path), confirm an upstream step in THIS SAME PLAN actually produces or defines it. Fix contradictions before submitting.

Orchestrator spot-checks 1-2 claims before fanning workers out on a plan.

## Standing rules

- **Test discipline — prune with every touch.** When changing code, update or delete the tests the change obsoletes in the same commit. Add new tests only when they catch a real regression: name the bug each test catches, or don't write it. Never leave old tests passing vacuously next to new ones, and never test implementation details (mock call shapes, internal state, schema snapshots).
- Subagents never commit or push; only the orchestrator or user does.
- Reviewing output is the user's job — no adversarial/review agent steps unless asked.
- No emojis anywhere.
