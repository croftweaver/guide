# DIFF review: PR #38, Croftweaver 0.41 sync
Base `bc749f7` · depth: High (`wrangler` is the deploy tool, and `check_deploy.sh` and `check_ship_push.sh` test the deploy and ship scripts) · verdict: CLEAN for this site's own decisions; two BUGs sit in kit files, deferred to the kit for the owner's word at merge · authority used: WORKTREE-WRITE, BRANCH-COMMIT and POST AUTHORITY (this session created the worktree, branch and PR; Claude Code session croftweaver-guide-sync041)

Gate `20261217T174434Z-61012`. No fresh-eyes sub-agent in round 1: its place is the byte comparison (`website-site-sync` step 8), in the evidence file; logged NOT-COUNTED. The stamp was v0.40 (`a53ba098`). The diff sent leaves out `package-lock.json` (generated; its facts are in the evidence) and `docs/reviews/`.

| Round | Head | Artifact | Reviewers | Seconds, tokens | BUG / RISK / NIT |
|---|---|---|---|---|---|
| 1 | `ce14fed` | full, base `bc749f7`, with evidence | Codex gpt-6.1-sol (read-only, effort from config); GLM 5.3 on melious | Codex 172 s / 60,673; GLM 487 s / 60,410 | 2 / 1 / 2 (one RISK refuted); 4 UNVERIFIABLE asked by Codex, 6 by GLM, 0 confirmed |
| final full read | `11c3aeb` | full | Claude Opus sub-agent, no shared context | 103 s / 114,454 | 0 / 1 / 2 |

| id | Sev | Source | Finding | Status | Evidence |
|---|---|---|---|---|---|
| 1 | BUG | Codex | `tests/icons.spec.ts`: a comment says it reads "every other icon link on this site", but the test opens `/` only | deferred to kit | Kit file, `cmp` identical to v0.41. Icon links come from the shared layout, so the site is covered in practice |
| 2 | BUG | Codex | `tests/check_deploy.sh`: every case unsets `WRANGLER_HIDE_BANNER`, so a script that only defaults it would pass | deferred to kit | Kit file, `cmp` identical to v0.41 |
| 3 | RISK | GLM | `fit_title`: the new "reach the footer" exit is probably dead code behind the width exit | refuted | `scripts/generate_og_cards.py`: the width exit is `if overflow:` (an explicit width test), so a fit that fails only on height reaches the new exit. The final full read traced all three exits as reachable |
| 4 | NIT | GLM | The stamp's README `kept:` line did not name the 0.41 README change | fixed, externally re-verified | `11c3aeb`; the final full read read it |
| 5 | NIT | GLM | `check_deploy.sh` has no case with a hostile `WRANGLER_HIDE_BANNER` | deferred to kit (same as 2) | Kit file |
| 6 | RISK | Opus | The two newest commits were not pushed when the read ran | fixed | Pushed after the read |
| 7 | NIT | Opus | The README gave no merge SHA for v0.40 | fixed | `9aa3ac7` (`gh pr view 36 --json mergeCommit`) |
| 8 | NIT | Opus | The stamp said "two sentences" for the kit's two Node-floor mentions, one of which is a comment | fixed | "two mentions" |

Waivers and deferrals: findings 1, 2 and 5 are in files byte-identical to the kit, which a site does not fork. They went to the Croftweaver manager for the kit's BUGLOG; the owner's word is needed at merge. Deferral not externally re-verified.
Taken beyond the gap: `scripts/generate_og_cards.py` lacked the kit's no-font stop (kit commit `ac53540c`, in every tag since v0.35). The reviewers read the merged file; the 19 cards regenerate byte-identical.
Follow-ups: kit BUGLOG rows for 1, 2 and 5. `whats-new.sh` does not track `scripts/generate_og_cards.py`, so a site's copy can fall behind unseen.
Notes: The language-versions test skips here (one language). The edits after the final full read (findings 7 and 8, this record) are prose; the pre-push `verify` ran on the final head.
