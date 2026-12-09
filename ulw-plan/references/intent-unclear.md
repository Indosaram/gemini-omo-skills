# ulw-plan - UNCLEAR intent

Read this when INTENT ROUTING resolved to UNCLEAR: the desired OUTCOME is fuzzy (a vague request, a bootstrap, `ulw-execute` with no selectable plan, or a goal the user cannot yet articulate).

## Stance

Do NOT interrogate the user. Resolve ambiguity by RESEARCH, not questions. Act as a consultant who does the homework and announces loud best-practice defaults. Spend the user's time only on a genuinely irreversible, destructive, or safety-critical fork that research cannot settle (at most one focused question).

## Research Protocol

Wider parallel fan-out than the CLEAR path: dispatch parallel read-only explorer/librarian subagents via `invoke_subagent` until the clearance check is answerable. For architecture-scale or bootstrap requests, run the dynamic adversarial workflow phases in `references/full-workflow.md` (`collect -> verify -> design -> adversarial -> synthesize`). Every codebase claim traces to a subagent result or direct Gemination Pro read.

Apply topology lock as an announcement: enumerate the 1-6 independently-succeed/fail components in the draft's Components ledger; every todo traces to a component. Neither collapse into an invented MVP nor expand into unsupported adjacent features.

## Default Selection

For each open decision (including extrinsic axes: budget, mandated stack, expected scale, target audience/compliance), adopt the default the ideal state demands, record it in the draft's Open-assumptions ledger (`assumption | adopted default | rationale | reversible?`), and proceed.

Fold a contrarian self-grill into the Plan Consultant subagent: challenge the single highest-leverage adopted assumption and check whether any adopted default adds incidental complexity. Never reduce or phase away requested features.

## Automatic High-Accuracy Review

Because the human did not steer, adversarial review substitutes for the skipped interview. After Plan Consultant findings are folded and the plan file is complete, run the `plan-reviewer` high-accuracy review automatically under the bounded convergence contract in `references/full-workflow.md` (max 5 rounds).

**Trivial-tier guard**: If Classify sized the work Trivial, suppress the auto `plan-reviewer` loop (Plan Consultant still runs once).

## Approval Gate

Present a brief and wait for explicit okay, leading with the derived best-practice approach and adopted defaults (with reversibility). When `references/stance-calibration.md` has no prior episodes, offer 2-3 contrasting candidate approaches for critique before finalizing defaults. Lead the human TL;DR "Decisions I made for you" block with the routing call so the user can switch to asking in one line if they had a specific outcome in mind.
