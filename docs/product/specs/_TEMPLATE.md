# <Feature name>

Status: draft | approved | in progress | done
Roadmap item: <e.g. v2.3>
Owner: <name>

## Problem
Who has it, and what do they do today?

## User story
As a <gabai | admin | congregant>, I want <X> so that <Y>.

## Success check
What changes in the gabai's real work, and how we will notice (for example, a list kept outside the system is no longer needed).

## Acceptance criteria
One row per criterion, written as Given / When / Then. The verification column names how it is proven: a test name (pytest, written and seen failing before the code), `manual` (checked by hand in the gabai pass), `eval` (assistant eval set, see `specs/assistant-evals.md`) or `review` (checked by `reviewer`). Prefer a test whenever the check can be automated. The owner approves this column together with the spec.

| # | Slice | Given / When / Then | Verification |
|---|---|---|---|
| 1 | 1 | Given ..., when ..., then ... | `test_...` |

## Out of scope
- ...

## Risks and open questions
Schema changes, auth/authz impact, sensitive congregant data, Hebrew date edge cases. Anything needing the owner's decision goes here.
- ...

## Slices
Ordered, each shippable on its own (one or two days).
1. ...
2. ...

## Gabai pass
One line per slice, written by the owner after trying it on realistic data: date, who tried it, result (accepted | fix | drop), notes.
- Slice 1: pending
