# DIFF review: new page, moving without losing rankings
Base `eadc31a` · depth: Normal (a page for users with steps they follow) · verdict: CLEAN · authority used: WORKTREE-WRITE, BRANCH-COMMIT and POST AUTHORITY (the app assigned this worktree and branch to this session, which opened the PR)

Gate `20261202T073941Z-84384`. Seats: Codex alone (REVIEW-RULES), gpt-6.1-sol, codex-cli 0.172.0, read-only; plus the fresh-eyes sub-agent that Normal depth owes in round 1 (claude-sonnet-5-5). No separate PLAN gate: a content page with no code, written from the manager's brief. Before round 1, each factual sentence was checked against the saved source text, one row each in the private hub's claims review; the hub's quote check and `npm run verify` passed (489 passed, 4 skipped), and passed again before round 2.

| Round | Head | Artifact | Seconds, tokens | BUG / RISK / NIT |
|---|---|---|---|---|
| 1 | `5a3ea4c` | full, `origin/main...HEAD`, trail excluded; evidence: claims rows, script log, Google's text | Codex 164 s / 60,910; fresh-eyes 53 s / 82,107 | 0 / 4 / 2 |
| 2 | `41c5be2` | delta since `5a3ea4c`, same evidence | Codex 103 s / 40,954 | 0 / 1 / 0 |

| id | Sev | Source | Round | Finding | Status | Evidence |
|---|---|---|---|---|---|---|
| 1 | RISK | Codex | 1 | After a domain change, testing old paths on the new preview leaves the old domain's redirects unchecked | fixed, externally_reverified | `41c5be2`: steps 4 and 9, and the `check_move.py` bullet |
| 2 | RISK | Codex | 1 | The steps leave out canonical tags, which can still name retired addresses | fixed, externally_reverified | `41c5be2`: step 8, with internal links |
| 3 | RISK | fresh-eyes | 1 | The months cited for three Google pages are not in the evidence | refuted | The evidence excerpt had cut them. The fetched pages end "Last updated 2026-11-16 UTC" (redirects), "2026-02-04" (status codes), "2025-12-18" (how Search works) |
| 4 | RISK | fresh-eyes | 1 | The sheet's results add up to 80 addresses, the check's to 81 | refuted | One address is in the list with and without its closing slash. The sheet counts one page, the check asks both. Compared the two files |
| 5 | NIT | fresh-eyes | 1 | The croftweaver.com anchors and /from-wordpress are not in the evidence | refuted | `id="email"` and `id="addresses"` are on https://croftweaver.com/from-wix; https://croftweaver.com/from-wordpress answers 200 |
| 6 | NIT | fresh-eyes | 1 | The v0.39 folder on GitHub is not shown to resolve | refuted | Answers 200 |
| 7 | RISK | Codex | 2 | "It changes nothing on the site" rests on a docstring only | refuted | Read in v0.39: every request goes through one `urllib.request.Request(url, headers=…)` in `wp_inventory.py:341`, with no body and no method, so a plain GET. `check_move.py` writes only its two report files, on the reader's own computer |

Waivers and deferrals: none.
Follow-ups: none.
Notes: round 2's one RISK was refuted, so no text changed after it and no round 3 was owed. The UNVERIFIABLE entries (Google's pages, the scripts' behaviour, the test run) were answered from the saved pages, the script runs of 2 December and the two verify runs; none became a finding.
