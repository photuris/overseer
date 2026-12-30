# Prototypes

A prototype is a quick version that the user wants to see and change before they decide to keep it. Only the user starts one, with words such as "prototype this" or "a quick POC". Never choose it yourself to save time. A throwaway experiment that tests an assumption during planning is not a prototype.

This file changes only the steps it names. The rest of `SKILL.md` still applies, including the lease, isolation, task files and executed Acceptance. Stricter user and local rules win.

## Limits

- **Branch.** In an existing project, work on a branch named `prototype/<slug>` and set `target:` to it. A new project with no release, no users and no real data can use its main branch. There, commit the line `Prototype: not yet reviewed, started at <commit>` near the top of the README, so that a fresh clone shows it.
- **Data.** Use synthetic or disposable data. A copy of real data counts as real data. Never deploy, release or write to a live system.
- **Risk.** Do no high-impact work. Replace the harmful path with a fake that cannot reach the real system, and list the real path under Deferred. Never connect a real effect to prototype code before graduation. If the user wants the real effect now, graduate first, or build it as ordinary work on a separate branch that shares no unreviewed prototype code.

## Record

Write `.overseer/prototypes/<slug>.md` when the user approves Gate 1, and `Prototype: <slug>` in `STATE.md`. The record outlives the run and is shared. Only the run whose lease claims both the branch and the record can change them. Copy Start and the Deferred list into `PLAN.md`.

```markdown
# weekly-summary
Status: open | graduated | dropped
Branch: prototype/weekly-summary
Start: <commit the prototype began from>
Last reviewed: <commit, at first the same as Start>
Tasks since review: 0
Shows: one week of hours, grouped by project
## Deferred
- error and empty states
- real sync, replaced by a fake
```

If the record is missing but the branch name or the README line shows a prototype, treat it as open. Take Start from the README line, or from the merge base with the main branch. Recover the Deferred list, `Last reviewed` and the task count from the plans and history that exist, and confirm the Deferred list with the user. If you cannot establish the review coverage or the count, run one defects-only review before more development. A drop needs no review.

## Steps

| Step | First version | Each later change |
| --- | --- | --- |
| Plan | Short plan with the smallest result worth showing, and short briefs | Short brief |
| Critique | One pass | None while the change stays inside Limits |
| Gate 1 | Yes. It approves the result, the limits and the Deferred list. | None while the change stays inside Limits |
| Acceptance and Smoke | You run them | You run them |
| Mutation proof, code review, separate verifier | Postponed | Postponed |
| Gate 3 | Show the working version and the Deferred list | The same |

When a change alters what the user sees, update Shows. Run the full suite at graduation, not before. Write Lessons when the prototype graduates or is dropped.

Postponed includes the reviews that `SKILL.md` makes mandatory for a new subsystem or a long `Allowed` list. It does not include review debt. When more than 5 completed tasks have passed since `Last reviewed`, run one review of that span before the next task. Count tasks across runs, but not the repairs from that review. Give the reviewer the Review file layout and this line in place of the blocking and fault block: "Flag defects only. Mark missing tests `minor` and run no mutations." Add the missing tests to Deferred. Set `Last reviewed` to the reviewed commit and `Tasks since review` to 0. Start never moves.

Fix a known defect before you accept the task, or list it under Deferred if the user agrees, and correct the Acceptance to match. Never present wrong behavior as working.

## Graduation

Graduation comes before a merge into any other branch of an existing project, a release, a deployment, a first user other than the requester, or real data. That includes a dropped prototype. A request such as "merge it" starts graduation. Tell the user that the full review comes first.

Copying part of a prototype into other work does not graduate the rest. Treat the copied code as new code in an ordinary task, classify it by its real effects there, and always send it to a reviewer.

1. Bring the branch up to date with the branch it will join. Skip this on a new project's main branch.
2. Classify the work again by its real effects, including each path that a fake stands in for.
3. Settle each Deferred item. Make it a task, or have the user agree to leave it out.
4. Plan this as ordinary work, with its critique and Gate 1.
5. Review the whole prototype. On a prototype branch, that is its full diff against the updated branch it will join. On a new project's main branch, it is Start to the candidate. Earlier defect-only reviews do not shorten it. Split a long span by area and leave no file out. Apply the mutation coverage, verifier, Smoke and recovery drill that each class requires.
6. Merge, then complete Gate 3. After the user accepts, set `Status: graduated` and remove the README line.

## Dropping it

Stop any running assignment, set `Status: dropped` with the reason and delete your lease. No review is due while the code stays unused. Keep the branch and the record until the user asks you to delete them.
