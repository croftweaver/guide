# Will I lose my Google rankings if I move my website?

**The short answer:** nobody can promise that you won't. Google says that with any significant
change to a site "you may experience [ranking](/glossary/#ranking) fluctuations while Google
recrawls and reindexes your site"
([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
What you can do is make sure that each old address that matters still leads somewhere, that your
pages still say what they said, and that you'd notice if something broke.

## First, what is changing?

- **Only the host.** Same domain, and every page keeps its address. Google has a short guide for
  this case: [Changing your hosting](https://developers.google.com/search/docs/crawling-indexing/site-move-no-url-changes).
  You need no redirects.
- **The addresses.** Say `/about-us.html` becomes `/about`. Google's guide is
  [How to move a site](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes).
  Each old address that matters needs a redirect.
- **The domain.** `example.com` becomes `example.net`. Use the same guide, plus Google's
  [Change of Address tool](https://support.google.com/webmasters/answer/9370220).

**And a new design at the same time?** Google's advice is "Change only one thing at a time"
([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
Its help page for moving to a new domain is blunter: if you combine a move "with a redesign of the
site's content and URL structure", then "you will probably see some traffic loss as Google might need to relearn and
reassess the individual pages"
([Google](https://support.google.com/webmasters/answer/9370220)). If you have to rebuild the site
to move it, we suggest you keep the addresses and the words, and change the look.

## What you control

**Where each old address leads.** A permanent redirect (its code is 301 or 308) sends visitors and
Google from the old address to the new one. Google recommends one "whenever possible" when a
page's address changes
([Google, Nov 2026](https://developers.google.com/search/docs/crawling-indexing/301-redirects)),
and tells you not to worry about the credit your pages earned from links: permanent redirects "don't
cause a loss in PageRank"
([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
An old address that answers "not found" instead is removed from Google's [index](/glossary/#index)
([Google, Feb 2026](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes)).

**That it leads to the right page.** Don't send everything to the home page. Google says that
redirecting many old addresses to one irrelevant page, such as the home page, "can confuse users and
might be treated as a soft 404 error"
([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)):
a page that looks fine but counts as "not found". If nothing replaces a page, let it go: "not found"
answers "are not necessarily a problem, if the page has been removed without any replacement"
([Google](https://support.google.com/webmasters/answer/7440203)).

**What your pages say.** We suggest you carry over the title, the headings and the text of each page
that brings you visitors. Improve them later, once the move has settled.

**That Google can get in.** If the new site was hidden from search engines while it was being
built, that has to end on the day you move. Google's list of common mistakes has a leftover
[noindex](/glossary/#noindex) or block in [robots.txt](/glossary/#robots-txt) on it
([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).

## What you don't control

- **How fast Google notices.** "There are no fixed crawl frequencies". As a general rule, Google says, "a small to
  medium-sized website can take a few weeks for most pages to move"
  ([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
- **Where you end up.** Google calls the ups and downs during a move temporary and normal, and says "a site's rankings will
  settle down over time"
  ([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
  It doesn't say that they settle where they were.
- **Everything else behind a ranking.** Google says relevance is "determined by hundreds of factors"
  ([Google, Dec 2025](https://developers.google.com/search/docs/fundamentals/how-search-works)).

So be careful with anyone who guarantees your rankings through a move. Google itself "doesn't
guarantee that it will crawl, index, or serve your page"
([Google, Dec 2025](https://developers.google.com/search/docs/fundamentals/how-search-works)).

## The move, step by step

The order is our suggestion. Google's own steps are in the guides linked above.

**Before**

1. **Set up [Search Console](/glossary/#search-console)** for the old site, if you haven't. Test 3
   on [Check your site](/check-your-site/) shows how. Write down which pages get the most clicks
   from Google, and which ones other sites link to. These are the addresses that matter most.
2. **List your old addresses.** Start with your [sitemap](/glossary/#sitemap), often at
   `yoursite.com/sitemap.xml`. Add the pages from step 1 if it leaves any out, and the PDFs and
   images people come for.
3. **Decide each one.** A table with two columns will do: the old address, and what happens to it.
   It keeps its address, it moves to a new one, or you let it go.
4. **Ask your new host how it does permanent redirects,** before you pay for it. Then set up one for
   each address that moves, straight to its final page. If the domain changes, the redirects have to
   answer at the old domain, so ask who will run them there once the old site is gone.
5. **Test before you switch.** Open the old addresses on the new site's preview and see where you
   land. A preview on your own computer may not follow your host's redirect rules, so use one that
   is online. To see the code too, use the command under
   ["Follow a redirect"](/seo-reference/#cmd-redirect).
6. **Copy your email records first** if your domain's DNS (the settings that say where its website
   and its email live) moves to another company. This has nothing to do with rankings, but without
   those records your email can stop.

**On the day**

7. **Lift any block** that hid the new site, and check that Search Console still accepts you as the
   owner. If your proof was a file or a tag on the old site, the new site needs it too
   ([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
   A new domain has to be added to Search Console as well.
8. **Check that the new pages name their new addresses.** That means the links between your pages, and
   the [canonical](/glossary/#canonical-url) tag, a line in a page's code that gives its main address.
   Google's guide asks for both to use the new addresses
   ([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
9. **Open some old addresses once more,** typed in full, with the old domain if it changed. The test on
   the preview couldn't show whether the old domain forwards.
10. **Submit the new sitemap** in Search Console. If the domain changed, use the Change of Address
    tool as well, after the redirects are in place
    ([Google](https://support.google.com/webmasters/answer/9370220)).

**After**

11. **Watch for "Not found (404)"** in Search Console's Page indexing report. If a page you moved is
    listed there, check its redirect.
12. **Compare with your notes from step 1,** after a few weeks rather than after a few days.
13. **Keep the redirects.** Google says "generally at least 1 year", and suggests you consider
    keeping them for good, for your visitors' sake
    ([Google, Aug 2026](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)).
    If you changed domains, Google recommends paying for the old one "for at least a year"
    ([Google](https://support.google.com/webmasters/answer/9370220)). The redirects need it.

## If you'd rather not check by hand

Croftweaver, which publishes this guide, has two free scripts for steps 3 to 5
([on GitHub, release 0.39](https://github.com/karero/croftweaver/tree/v0.39/skills/wordpress-inspector/scripts)).
They're made for someone who works with an AI coding assistant or a terminal. They belong to a
helper for WordPress sites, but both take any plain list of addresses, one per line. Download the
whole folder: the scripts use each other.

- **`make_redirects.py`** turns the list into a table to fill in, then writes the redirects from it.
  The redirects are in Cloudflare's format. For another host, the table is still your list.
- **`check_move.py`** asks the new site for each old address and sorts the answers: kept, redirected,
  let go, missing, or sent to the home page, among others. It changes nothing on the site. The new
  site has to be online, as a preview or live. If you change domains, it doesn't check whether the old
  domain forwards.

**What we ran, on 2 December 2026:**

- **A public Wix site that isn't ours.** We gave `make_redirects.py` the 68 addresses in its sitemap.
  It wrote the table, with every new address still empty, and printed
  `68 pages in moves.csv: fill in new_address for each`.
- **A live site of our own that isn't built with WordPress.** We used 81 addresses: the 44 pages in
  its sitemap, and 37 old addresses that its redirects already cover. From the filled-in table,
  `make_redirects.py` wrote a file with 70 lines. We didn't publish that file. `check_move.py` then
  asked the live site for all 81: 44 kept, 36 redirected, and one old page sent to the home page,
  which it reports as a problem.

**What that doesn't show.** It isn't a whole move from start to finish, and it says nothing about
rankings. And a script can only check the addresses on your list, so take most care over the list.

## Moving from Wix, Squarespace or WordPress?

For Wix and Squarespace, Croftweaver's page has the details: what comes along,
[the email records](https://croftweaver.com/from-wix#email), and
[one row per old page](https://croftweaver.com/from-wix#addresses) for your Google rankings. For
WordPress, see [From WordPress to Astro](https://croftweaver.com/from-wordpress). Both describe
moving to a Croftweaver site. The steps on this page aren't tied to one host.

---

Checked on 2 December 2026.
