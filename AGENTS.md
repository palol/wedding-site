# Wedding site agent instructions

## Preview deployments

Keep intermediate changes local. Run checks and review the full diff before pushing.
Do not push checkpoints or trigger manual deployments while iterating.

When authorized, push the final changes to the PR branch at most once per agent turn.
Batch follow-up fixes on the same PR. Do not trigger a second preview if a push already started one.
Wait for explicit approval before merging or deploying to production.
