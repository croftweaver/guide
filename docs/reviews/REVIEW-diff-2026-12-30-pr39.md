# DIFF review: PR #39, Croftweaver 0.43 sync
Base `b8b8d57` · depth: High (`ship.sh`, `deploy.sh`, the deploy tool's version and publishing text change) · verdict: CLEAN at `fa783c0` · authority used: WORKTREE-WRITE, BRANCH-COMMIT and POST AUTHORITY (this session, croftweaver-guide-sync043, created the worktree, branch and PR)

Gate `20261230T112710Z-22031`. The diff sent leaves out `package-lock.json` (generated; its facts are in the evidence file) and `docs/reviews/`. Codex is codex-cli 0.180.0, gpt-6.1-sol, read-only, effort medium from config. GLM is glm-5.3 on melious (HTTP API, text only). Fresh-eyes is a Claude Sonnet 5.6 sub-agent; the final read is a Claude Opus 5.6 sub-agent; neither saw the authoring conversation.

| Round | Head | Artifact | Reviewers | Seconds, tokens | BUG / RISK / NIT |
|---|---|---|---|---|---|
| 1 | `55d8ab4` | full, base `b8b8d57`, with evidence | Codex; GLM; fresh-eyes | Codex 174 s / 100,042; GLM 252 s / 38,061; fresh-eyes 117 s / 161,246 | Codex 1/0/0; GLM 0/2/3; fresh-eyes 2/0/1; 0 UNVERIFIABLE confirmed |
| wording check | `22781db` | delta since `55d8ab4` | Codex | 97 s / 58,018 | 0 / 0 / 0 |
| final full read | `22781db` | full | Claude Opus | 271 s / 147,446 | 0 / 0 / 4 |
| wording check | `fa783c0` | delta since `22781db` | Codex | 69 s / 34,647 | 0 / 0 / 0 |

| id | Sev | Source | Finding | Status | Evidence |
|---|---|---|---|---|---|
| 1 | BUG | Codex, fresh-eyes | README and stamp said `AGENTS.md` names `.claude/settings.json`; `SETUP.md` does | fixed, externally re-verified | `22781db` |
| 2 | BUG | fresh-eyes, GLM (as NIT) | Versions credited to 0.43 that 0.42 brought | fixed, externally re-verified | `22781db` |
| 3 | NIT | fresh-eyes | `BRAND.md` and `POSITIONING.md` are missing too | fixed, externally re-verified | `22781db` |
| 4 | RISK | GLM | `ship.sh` treats any network line after the gate passed as a mid-transfer drop, which holds only if git connects before the pre-push hook | refuted | Run with git 2.54.0 and a fake SSH command: the SSH call was logged before the hook ran. Kit file |
| 5 | RISK | GLM | Files that differ from the kit might hide an unmerged kit change | refuted | `git diff --stat v0.41 v0.43 -- skills/new-website/templates` lists only `PUBLISHING.md`, `package.json`, `package-lock.json`, `deploy.sh`, `ship.sh`, `check_analytics_gate.sh`, `check_ship_push.sh`, all handled |
| 6 | NIT | GLM | The stamp's `PUBLISHING.md` line did not record the 0.43 change | fixed, externally re-verified | `22781db` |
| 7 | NIT | GLM | `AGENTS.md` names files this repo lacks | follow-up | Older than this change; recorded in the README |
| 8 | NIT | Opus | The README's 0.41 entry had no merge commit | fixed, externally re-verified | `fa783c0` |
| 9 | NIT | Opus | The PR body said `AGENTS.md` names all three missing files | fixed | PR body edited |
| 10 | NIT | Opus | "Left on purpose" listed files nobody decided about | fixed, externally re-verified | `fa783c0` |
| 11 | NIT | Opus | A heading in `tests/check_ship_push.sh` states "GitHub's idle timeout" as the cause; `ship.sh` says it is only probable | deferred to kit | Kit file, taken as is |

Waivers and deferrals: finding 11 goes to the Croftweaver manager. No BUG or RISK is waived.
Follow-ups: decide whether to add the kit's `.claude/hooks/git-stand.mjs`, `.claude/settings.json` and `CONTENT_GUIDE.md`, or to drop the names (7).
Notes: Round 1's two BUGs were wrong sentences in the sync notes, not in what runs, so no round 2 was owed. The commit adding this record changes only `docs/reviews/`.
