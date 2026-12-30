# DIFF review: AGENTS.md stops naming files this site does not have
Base `0fd5d1d` · depth: Normal (`AGENTS.md` is an instruction file agents load) · verdict: CLEAN

Gate `20261230T143332Z-8288`. Codex alone, as the maintainer's review rules set it for this kind of change.

| Round | Head | Reviewers | Seconds, tokens | BUG / RISK / NIT |
|---|---|---|---|---|
| 1 | `063cbe4` | Codex gpt-6.1-sol (read-only, medium effort) | 51 s / 37,661 | 0 / 0 / 0 |
| 1, fresh eyes | `063cbe4` | Claude Sonnet sub-agent, no shared context | not recorded | 0 / 0 / 2 |

| id | Sev | Source | Finding | Status |
|---|---|---|---|---|
| 1 | NIT | Sonnet | `tests/TESTS-VERSION`: "the bundled skills" said more than was removed; only the `website-design-system` pointer went | fixed after the round, not externally re-verified |
| 2 | NIT | Sonnet | `tests/positioning.spec.ts:69` tells the reader to add a page to `POSITIONING.md`, which is left out | left: a kit test file, and it only warns |

Codex could not verify the hook's own behaviour, the private hub's drafts, or that the files were missing at the base commit. The last was checked with `git cat-file -e origin/main:<path>` before the change: all six paths were missing.
Checks: `npm run verify` green on `063cbe4` (490 passed, 4 skipped); the pre-push hook runs it again on the final head.
