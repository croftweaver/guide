# DIFF review: Dependabot minor and patch updates (#34)
Base `be11f55` · depth: Normal · verdict: clean at `ad37166` (1 round, 2 finding rows: 1 BUG fixed, 1 NIT kept) · Dependabot's commit, main merged in, and the notes made by the Croftweaver manager `local_b167fc3a-03fc-48fb-89ed-3818dcde3251`

Depth and seats: Normal, because `package.json` changes and new transitive packages come in. Codex alone (REVIEW-RULES), plus the round-1 fresh-eyes pass on Sonnet, which read this branch and karero/croftweaver-site#211 in one go (101,999 tokens, logged half to each). No separate PLAN gate: the owner asked for "Review and merge the two Dependabot PRs", and the evidence file says what, why and how. Gate `20261202T153923Z-48142`.

| # | Source | Kind | Finding | Disposition |
|---|---|---|---|---|
| 1 | fresh eyes, Codex | BUG | `tests/TESTS-VERSION` said only two changes to `PUBLISHING.md` were taken, while this branch adds the billing note there | Fixed in `ad37166`; Codex read that commit and says it fixes it |
| 2 | fresh eyes | NIT | `tests/check_deploy.sh` and `tests/check_ship_push.sh` say "checked on 4.162.0" | Kept: dated measurements |

Codex also corrected the evidence file: 18 of the added packages sit under Astro, not 20. Recounted: 18. It could not repeat the builds, the audit or the dry run offline; they were run by the host, as below.

Evidence, before the last notes commit:

- `npm run build` on `origin/main` and on this branch, then `diff -rq`: only `build.txt` (the commit marker) differs.
- `npm run check`: 0 errors. `npx wrangler deploy --dry-run` with 4.169.0 exits cleanly.
- Lockfile against `main`'s: 63 packages added (18 under Astro, the rest development only), 2 removed, two transitive major versions (sisteransi 2, sitemap 10), no new install script, every address on registry.npmjs.org with a hash.
- `npm audit`: the same advisory before and after, GHSA-37g9-w4hg-h9qr (`ws`, through Wrangler, development only). With `--omit=dev`: 0. This change neither adds nor removes it.
- Wrangler's login asks for `billing:write` from 4.168 on. The owner accepted that for the toolkit's starter on 2026-11-27.

The full Playwright suite runs in the pre-push hook and in CI on the head that merges.

Cost: 96,242 Codex tokens; fresh eyes about 51,000 (Sonnet).
