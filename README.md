# Croftweaver Guide

Source of https://guide.croftweaver.com: a small guide to getting found on Google and in AI
answers. Built with Astro from the Croftweaver starter (kit version: see "Toolkit sync"), served by a Cloudflare
Worker that runs no code of its own.

- `npm install`, then `npm run dev` to work locally. `npm run verify` is what the pre-push
  hook runs: type check, build and the Playwright tests. CI runs those too, plus a few more
  guards (see `.github/workflows/ci.yml`).
- `npm run deploy:preview` builds the site and puts a Preview online with Wrangler, using your
  own Cloudflare login. `npm run deploy:live` does the same for the live Worker, but this
  site does not use it. Live goes through `npm run ship`, which pushes `main` to `production`;
  Cloudflare's Workers Builds builds that branch (`npm run build`, then `npx wrangler deploy`;
  builds for other branches are off).
- `wrangler.jsonc` has no `main`, so only the built files in `dist/` are served. The starter's
  `functions/` folder (Pages Functions) was removed, and with it the analytics server mode.
- `PUBLISHING.md` explains publishing step by step.
- `tests/check_analytics_gate.sh` is not part of CI or `npm run verify`; run it by hand after
  any change to analytics or `public/_headers`.

## Toolkit sync

How this site follows the Croftweaver kit. Method: the `website-site-sync` skill.

- **Last synced:** v0.43 (`58e1c150d2d56c6f27f5778db05b85c8610f4983`, spanning 0.42 and 0.43), PR #39, 2026-12-30. Before it: v0.41 (`5eff3fbb`, PR #38 at `b8b8d57`), v0.40 (`a53ba098`, PR #36 at `9aa3ac7`), v0.39 (`6bd794ea`, PR #32 at `075a1437`), v0.38 (`8e3c002e`, PR #30 at `96ba226e`), v0.36 (`39118dc7`, PR #27 at `eefe17a`). v0.37 changed no template. The stamp is `tests/TESTS-VERSION`.
- **Kept at each sync:** `AGENTS.md` and `PUBLISHING.md` are merged by hand (the site's filled slots, its §5, its two-stage Workers text), `tests/navigation.spec.ts` keeps its footer test, `package.json` (Dependabot keeps it current; the Node floor, sitemap, `node-html-parser` and the `css-what` override of 0.41, and the Astro, Playwright and Wrangler versions and the `css-select` override of 0.42, came from the kit; `@types/node` stays on ^24), `wrangler.jsonc` and this README stay the site's own. The `kept:` lines in `tests/TESTS-VERSION` say what of the kit's change was not taken.
- **Left on purpose:** `orphan-exempt.txt` does not exist, as no page is left unlinked on purpose (a missing file means none). The site has no bundled `.claude/skills`, so the kit's skills are not synced. Also left out (decided 2026-12-30): `.claude/hooks/git-stand.mjs`, `.claude/settings.json`, `CONTENT_GUIDE.md`, `BRAND.md` and `POSITIONING.md`. `AGENTS.md` therefore drops the kit's lines about them; whoever adds one of these files later takes its lines back from the kit's `AGENTS.md`. `SETUP.md` still says how to add the hook and the settings.
- **Checks:** `npm run check`, `npm run build`, `bash tests/check_analytics_gate.sh`, `bash tests/check_deploy.sh`, `SHIP_TEST_TTY=1 bash tests/check_ship_push.sh`, `npx playwright test`.
- **Extra steps:** none.
- **Ships:** `npm run ship` from the owner's folder pushes `main` to `production`; Cloudflare's Workers Builds builds that branch.
