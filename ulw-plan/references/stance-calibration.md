# ulw-plan - stance calibration

Read this alongside your intent reference before the first user-facing question. Intent routing decides WHAT gets asked; stance decides HOW those forks reach the user.

**FIREWALL**: Stance chooses question form, pacing, and batching. It NEVER reinterprets what a reply meant, and no stored profile may bias fork-reply classification.

## Renderers

- **batch**: All surviving forks in one brief, recommended default first; a skipped fork resolves to its default.
- **one-by-one**: One fork per turn for users who own decisions individually.
- **examples-first**: Present 2-3 contrasting concrete approaches and ask which is closest and what is wrong.

Honor any user request to switch renderer immediately.

## Opening Stance

1. **Cold start (no prior episodes)**: `CLEAR` intent -> `one-by-one`; `UNCLEAR` intent -> `examples-first`.
2. **Prior episodes exist** (if local memory records planning-style episodes): Generalize from the episodes most similar to this repo/domain context.
3. Announce the chosen stance in one line beside the intent verdict, with an explicit opt-out ("say the word to switch, or say 'you decide' to adopt the recommended default").

## Fork-Reply Classification

Evaluate whether each reply made the fork USABLE:

| State | Meaning | Action |
| --- | --- | --- |
| `RESOLVED` | One implementable outcome (exact label, semantic equivalent, constraint leaving one option, or explicit delegation) | Record decision and continue |
| `RESOLVED_BUT_UNINFORMED` | Names an outcome but reveals a misconception about its consequence | Correct misconception in one line; defaultable fork -> adopt recommendation with visible veto; owner-decision -> one informed yes/no |
| `UNRESOLVED_PROGRESS` | Still open, but reply added decision-relevant info | Fold info, answer raised questions, re-render THIS fork only |
| `UNRESOLVED_BLOCKED` | Still open, nothing decision-relevant added | Re-render THIS fork as 2-3 concrete outcomes with recommendation first and one material consequence each |

After two `UNRESOLVED_BLOCKED` replies on distinct forks, offer the renderer menu once (`continue as-is` / `defaults for the rest` / `examples-first`).

## Override Gates

Phrases like "질문 그만", "니가 정해", "알아서", "stop asking", or "you decide" take effect only after three checks:

1. **Speech act**: Direct affirmative instruction now (not negation, quotes, or hypotheticals).
2. **Intent**: Classify as delegate-this-fork, delegate-remainder, stop-interview, recommendation-request, or process-fix.
3. **Scope**: Take the narrowest supported reading.

**INVARIANT**: No override phrase silently authorizes an irreversible, destructive, or paid-spend decision. When questions are stopped, consolidate all surviving owner-decisions into ONE final authorization block (recommended choice + material consequence each).
