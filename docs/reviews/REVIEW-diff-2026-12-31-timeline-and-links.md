# DIFF review: our own timeline since launch, and two links to croftweaver.com
Base `7a0003e` · depth: Normal · verdict: CLEAN at round 3 (no BUG or RISK open) · made by the Croftweaver manager session `local_b167fc3a-03fc-48fb-89ed-3818dcde3251`.

Task: `/how-long` said "Not launched yet"; it now holds the dated log since 9 November 2026. `/llms-txt` loses its "after launch" sentence, and `/why-ai-doesnt-mention-you` links the weekly AI check.

Depth and seats: Normal, Codex alone (REVIEW-RULES): public text, nothing in the High row. Fresh-eyes (Sonnet) in round 1, one run for this change and croftweaver-site's. Gate `20261231T112653Z-62774`.

| Round | Head | Artifact | Seconds, tokens |
|---|---|---|---|
| 1 | `c26cb44` | full | Codex gpt-6.1-sol 79 s / 44,508; fresh-eyes (Sonnet 5.6) 95 s / about 80,000 (half of a shared run) |
| 2 | `b94ad65` | delta | Codex 75 s / 44,014 |
| 3 | `3e37269` | delta | Codex 59 s / 24,950 |

| id | Sev | Source | Round | Finding | Status | Evidence |
|---|---|---|---|---|---|---|
| F1 | BUG | fresh-eyes | 1 | the weekly AI check read as a service run for the owner | fixed, externally re-verified | `b94ad65`: the owner sets it up, and it needs paid keys |
| F2 | BUG | fresh-eyes | 1 | the log promises every link but left some out | fixed, externally re-verified | `b94ad65` adds genai-wednesday.de (production push 10 November 2026), the toolkit on GitHub and croftweaver.com's llms.txt |
| F3 | RISK | fresh-eyes | 1 | silent on Google's sitemap submission and on IndexNow | fixed, externally re-verified | `3e37269` |
| F4 | RISK | fresh-eyes | 1 | "no record" of who fetches llms.txt went further than was checked | fixed, externally re-verified | `b94ad65` |
| F5 | RISK | fresh-eyes | 1 | croftweaver.com's new links belong in the log once live | follow-up | a dated row after that site ships |
| F6 | NIT | fresh-eyes | 1 | "our home page" was ambiguous | fixed | `b94ad65` |
| F7 | NIT | fresh-eyes | 1 | page footers keep "Checked on 3 November 2026" | left | that date covers the sources |
| C1 | RISK | codex | 1 | Bing's first report is not proof of the day it listed the page | fixed, externally re-verified | `b94ad65`: "first reported" |
| C2, C3 | RISK | codex | 2 | "we haven't submitted a sitemap or used IndexNow" went beyond the records | fixed, externally re-verified | `3e37269` states what the records show on 31 December |
| C4 | NIT | codex | 3 | "no IndexNow key" against "no key file" | left | IndexNow needs the key as a file on the site, and the built site has none |

Claims: Codex runs offline and marks outside facts UNVERIFIABLE. The session read each one on 31 December 2026: Search Console's and Bing Webmaster Tools' APIs, GitHub's push record of the `production` branches, and the live pages.

Checks at `3e37269`: `npm run check` 0 errors, `npm run build`, Playwright 490 passed, 4 skipped, the three `tests/check_*.sh`; the page viewed at phone width.
