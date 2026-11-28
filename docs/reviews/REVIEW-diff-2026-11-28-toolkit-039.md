# DIFF review: Croftweaver 0.39 frozen copies
Base `3de40db` · depth: High (the diff touches `ship.sh`, `check_ship_push.sh` and `PUBLISHING.md`, the skill's deploy row) · verdict: CLEAN for this site's own decisions; one BUG and several RISKs and NITs sit in kit files, for the owner to waive or park at merge · authority used: WORKTREE-WRITE, BRANCH-COMMIT and POST AUTHORITY (this session created the worktree, branch and PR)

Gate `20261128T163746Z-37843`. Seats: Codex gpt-6.1-sol (read-only, `CODEX_EFFORT=config`) and GLM 5.3 on melious (REVIEW-RULES: deploy scripts). No fresh-eyes sub-agent: its place is the byte comparison (skill step 8, Daniel 2026-11-19), in the evidence file. Both seats saw the whole diff (trail excluded) with that evidence file: how each of the 14 changed template files was handled, and `B1 tracked` against tag v0.39. The stamp was v0.38 (`8e3c002e`).

| Round | Head | Artifact | Seconds, tokens | BUG / RISK / NIT |
|---|---|---|---|---|
| 1 | `dfeb0d1` | full, `origin/main...HEAD`, trail excluded | Codex 199 s / 74,316; GLM 290 s / 41,531 | 1 / 3 / 3 in kit files; 0 / 1 / 1 in this site's own decisions |

The one own-site RISK was fixed by running what the evidence only named (below). The own-site NIT is the "merge SHA to follow" pattern from 0.38. No text this site owns changed afterwards, so no round 2 is owed.

| id | Sev | Source | Finding | Status | Evidence |
|---|---|---|---|---|---|
| 1 | BUG | Codex | `language-versions.spec.ts`: a page that omits its own URL from its hreflang list can be left out of a comparison group, so differing versions can be skipped | deferred to kit | Kit file, byte-identical (B1). This site has no hreflang link (Codex counted 0 in 19 built files) and the test skipped here |
| 2 | RISK | GLM | Evidence gave no results for the full suite and `check_ship_push.sh` | fixed | `check_ship_push.sh` with `SHIP_TEST_TTY=1`: 96 outcomes, 732 checks, exit 0. Full Playwright run after installing browser build 1254: 474 passed, 4 skipped (3 in `email.spec.ts`, no address through EmailLink; `language-versions.spec.ts`, one language). `npm run check`: 0 errors. `check_analytics_gate.sh` and `check_deploy.sh`: exit 0 |
| 3 | RISK | GLM | `playwright.config.ts`: the headless-shell folder names and the Rosetta rule are not shown to match what Playwright downloads | deferred to kit | Kit file, byte-identical. Codex read Playwright's own code and found the mapping right (VERIFIED); the browser here launched from the expected path |
| 4 | RISK | GLM | `positioning.spec.ts`: `h1 + p` finds no intro if anything sits between the `<h1>` and the paragraph | deferred to kit | The kit's choice (0.39, `bba29a70`); the merged hunk is the kit's own. The site's two terms pass |
| 5 | NIT | GLM | README names a PR number and a SHA still to come | accepted | The 0.38 sync did the same and a follow-up PR fills the SHA; the number is checked against the opened PR |
| 6 | NIT | GLM | `playwright.config.ts`: an unknown `PLAYWRIGHT_HOST_PLATFORM_OVERRIDE` value maps to a linux key | deferred to kit | Kit file, byte-identical |
| 7 | NIT | GLM | `icons.spec.ts`: `sizes` is checked on the apple icon and the manifest only, not on `rel=icon` links | deferred to kit | Kit file, byte-identical |

Waivers and deferrals: finding 1 is a BUG in a file byte-identical to the kit, which a site does not fork; 3, 4, 6 and 7 are RISKs and NITs there. They go to the kit's BUGLOG through the Croftweaver manager, and the owner's word is needed at merge for the BUG. Deferral not externally re-verified.
Follow-ups: kit BUGLOG rows for 1, 3, 4, 6 and 7.
Notes: Codex marked three claims UNVERIFIABLE (upstream objects were not in the review copy, results of the browser run, Cloudflare's purge authorization, which this diff only rewords); none is a claim of this site's own. The Playwright browser build 1254 was missing on this Mac and was installed with Daniel's yes in chat.
