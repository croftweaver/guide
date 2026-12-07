# DIFF review: PR #36, Croftweaver 0.40 frozen copies
Base `24667ce` · depth: High (`wrangler` is the deploy tool, and `check_ship_push.sh` tests the ship script) · verdict: CLEAN for this site's own decisions; one RISK and three NITs sit in kit files, for the owner's word at merge · authority used: WORKTREE-WRITE, BRANCH-COMMIT and POST AUTHORITY (this session created the worktree, branch and PR)

Gate `20261207T104940Z-19323`. No fresh-eyes sub-agent: its place is the byte comparison (`website-site-sync` step 8), in the evidence file. The stamp was v0.39 (`6bd794ea`).

| Round | Head | Artifact | Reviewers | Seconds, tokens | BUG / RISK / NIT |
|---|---|---|---|---|---|
| 1 | `7322284` | full, base `24667ce`, with evidence | Codex gpt-6.1-sol (read-only, effort from config); GLM 5.3 on melious | Codex 217 s / 57,914; GLM 352 s / 30,604 | 1 / 1 / 1; 7 UNVERIFIABLE asked, 0 confirmed |
| final full read | `92d0e28` | full | Claude Opus 5.5 sub-agent, high effort, no shared context | 200 s / 115,880 | 0 / 0 / 3 |
| wording pass | `bed9934` | delta since `7322284`, with evidence | Codex gpt-6.1-sol | 98 s / 41,386 | 0 / 0 / 0 |

| id | Sev | Source | Finding | Status | Evidence |
|---|---|---|---|---|---|
| 1 | BUG | Codex | The README's intro still said kit v0.39 | fixed, externally re-verified | `92d0e28`: the intro points to "Toolkit sync" instead of repeating a number |
| 2 | NIT | GLM | README says Dependabot keeps `package.json` current, but this sync changed the wrangler pin by hand | fixed, externally re-verified | `92d0e28` |
| 3 | RISK | GLM | `check_ship_push.sh` diagnoses and keeps its work folder only after a stop the ERR trap named; other part-way stops still delete it | open, deferred to kit | Kit file, byte-identical to v0.40. The final read saw `rg_err` stay empty for a subshell failure on bash 3.2 |
| 4 | NIT | Opus | Same file: "(BUGLOG)" in a comment points nowhere in a site | deferred to kit | Kit file |
| 5 | NIT | Opus | Same comment states a narrower scope than the code has | deferred to kit | Kit file |
| 6 | NIT | Opus | `language-versions.spec.ts`: one fault can print two failure lines | deferred to kit | Kit file |

Waivers and deferrals: findings 3 to 6 are in files byte-identical to the kit, which a site does not fork. They went to the Croftweaver manager for the kit's BUGLOG; finding 3 needs the owner's word at merge.
Follow-ups: kit BUGLOG rows for 3 to 6.
Notes: The 0.39 sync's deferred BUG (a page that leaves itself out of its language links) is what v0.40's `language-versions.spec.ts` fixes. This site has one language, so the test skips here.
