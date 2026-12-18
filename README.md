# gemini-omo-skills

A collection of custom Gemini skills porting the [mhc](https://github.com/Indosaram/mhc)/omo plan-execute-research-verify workflow (`ultrawork`, `ulw-plan`, `ulw-execute`, `ulw-loop`, `ulw-research`) to **Gemini Task + [Gemination](https://github.com/remorser58/gemination)** with **BlackGemini independent main-session workers** (fallback: native `invoke_subagent`).

## Included Skills

- **ultrawork** (`ultrawork/SKILL.md`): Outcome-first, evidence-driven engineering and end-to-end verification directive.
- **ulw-plan** (`ulw-plan/SKILL.md`, `references/`, `scripts/`): Explore-first planning consultant that produces a decision-complete `.omo/plans/<slug>.md` work plan before coding using parallel read-only BlackGemini session workers.
- **ulw-execute** (`ulw-execute/SKILL.md`): Orchestrator that executes `.omo/plans/` work plans using git worktrees, parallel BlackGemini independent main-session workers, and independent verification.
- **ulw-loop** (`ulw-loop/SKILL.md`, `references/`): Goal-like ultrawork execution loop that decomposes work into checkpointed, evidence-bound goals with persistent `.omo/ulw-loop` state, git worktree isolation, parallel BlackGemini session workers, tree-bound evidence, and independent verification.
- **ulw-research** (`ulw-research/SKILL.md`): Maximum-saturation parallel research orchestrator with BlackGemini main-session swarms, `EXPAND` lead chasing, adversarial skeptic debate, code-backed claim verification, claim-graph gating, and cited synthesis.

## Prerequisites

- **Gemini** with custom user skills enabled
- **[Gemination](https://github.com/remorser58/gemination)** MCP connector for local file, git worktree, test, and QA execution
- **BlackGemini** (recommended) for independent multi-account main-session worker spawning (`POST /api/workers/spawn`); falls back to native `invoke_subagent` when unreachable
- **Node.js** or **Bun** (for running `ulw-plan/scripts/scaffold-plan.js`)

## Installation

### Option 1: Copy-Paste Install Prompt for Gemini

Paste the prompt below directly into Gemini to clone the repository and register all five skills:

```text
@gemination Clone https://github.com/Indosaram/gemini-omo-skills into a local folder (e.g. ~/Documents/gemini-omo-skills) and register all five skills (ultrawork, ulw-execute, ulw-plan, ulw-loop, ulw-research) as user skills in my account:
- Save ultrawork, ulw-execute, and ulw-research as single-file SKILL.md skills.
- Save ulw-plan and ulw-loop as multi-file skills (skill_dir) including their references/ and scripts/.
- If multi-file skill_dir saving is not supported in this environment, give me the local paths to the cloned ulw-plan.zip and ulw-loop.zip so I can upload them directly in the Skills Manager UI.
```

### Option 2: Manual Upload via `.zip`

1. Download `ultrawork.zip`, `ulw-execute.zip`, `ulw-plan.zip`, `ulw-loop.zip`, and `ulw-research.zip` from [Indosaram/gemini-omo-skills](https://github.com/Indosaram/gemini-omo-skills).
2. Open the Gemini **Skills Manager UI** and upload each `.zip` file.

## Basic Workflow

1. **Plan**: Run `ulw-plan` before coding to research the codebase and generate `.omo/plans/<slug>.md`.
2. **Execute**: Run `ulw-execute <slug>` to execute the approved plan (`--worktree`, `--make-pr`, and `--ship` supported).
3. **Goal Loop**: Run `ulw-loop` for multi-phase, checkpointed goal execution with persistent `.omo/ulw-loop/` state and tree-bound evidence until `WHEN TO STOP` holds.
4. **Deep Research**: Run `ulw-research` for exhaustive parallel investigation with `EXPAND` lead chasing, skeptic debate, code verification, and cited synthesis.
5. **Direct High-Rigor Work**: Invoke `ultrawork` for standalone tasks that need strict implementation and real-surface QA without a full plan file.
