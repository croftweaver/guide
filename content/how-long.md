# How long until Google and AI assistants find a new website?

**The short answer:** Google gives ranges: days to weeks
([Google, Dec 2025](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)).
For AI assistants, some companies have measured new pages on sites that already exist; one found
medians of four days to about three weeks
([MaxAEO, Jul 2026](https://maxaeo.ai/blog/time-to-citation-ai-search/)). For a brand-new website,
we found no published measurement, with a stated method, of how long AI assistants take to first
cite it ([what we searched](search-records.md#how-long)). So we're measuring our own.

## Google, in its own words

- **Crawling:** "Crawling can take anywhere from a few days to a few weeks"
  ([Google, Dec 2025](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)).
- **Listing a page:** "Indexing typically takes only a day or so, but can take much longer in some
  cases", and "a few days" for a page Google hasn't seen before
  ([Google](https://support.google.com/webmasters/answer/9012289)).
- **Seeing results of your changes:** "Some changes might take effect in a few hours, others could
  take several months"
  ([Google, Dec 2025](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)).
- **A new site with few links:** "[Googlebot](/glossary/#googlebot) might not discover your pages if no other sites link to
  them" ([Google, Dec 2025](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)).

To be shown as a link in Google's [AI Overviews](/glossary/#ai-overviews) and
[AI Mode](/glossary/#ai-mode), a page has to be listed in Google's [index](/glossary/#index) and "eligible to be shown in Google Search with a [snippet](/glossary/#snippet)"
([Google, Dec 2025](https://developers.google.com/search/docs/appearance/ai-features)).

## AI assistants: what has been measured

All three measurements below are new pages on sites that already existed. Each comes from a company
that sells [SEO](/glossary/#seo) or AI-visibility services, none says who paid, and none was published outside the
company's own website.

**When do the [crawlers](/glossary/#crawler) come?** Presenc AI put 300 new pages live on its own site in March 2026 and
watched its logs. The first visits came from [GPTBot](/glossary/#gptbot) after "14 minutes",
[OAI-SearchBot](/glossary/#oai-searchbot) after "2 hours 18 min",
[ClaudeBot](/glossary/#claudebot) after "4 hours 42 min" and [PerplexityBot](/glossary/#perplexitybot) after "6 hours 11 min"
([Presenc AI](https://presenc.ai/research/how-fast-ai-crawlers-index-new-pages)). A visit isn't a
[citation](/glossary/#citation), though.

**When do they cite you?** MaxAEO followed 740 new pages on 132 companies' sites between February
and May 2026. The median days to a first citation: Perplexity 4, Google AI Mode 6, ChatGPT 11,
Microsoft Copilot 13, Gemini 16, Google AI Overviews 18, Claude 22. Across all the sources it tracked,
stronger sites were faster: 7 days for the top third, 21 for the bottom third
([MaxAEO, Jul 2026](https://maxaeo.ai/blog/time-to-citation-ai-search/)).

**On a very strong site:** Semrush published 81 new pages on its own blog. "Within 24 hours of
publishing, 29 pages (36%) got cited in Google AI Mode"; ChatGPT cited eight on the first day and
"34 pages (42%) by day 30". Semrush adds: "The fast initial pickup could be because of the fact that
our domain authority is quite strong"
([Semrush, Dec 2025](https://www.semrush.com/blog/how-fast-do-ai-search-platforms-cite-new-content/)).

## And for a brand-new website?

We found no published measurement, with a stated method, of how long ChatGPT, Perplexity, Claude,
Google AI Overviews or AI Mode take to first cite a brand-new website: a new domain, rather than a
new page on a site that already exists
([what we searched, 29 October 2026](search-records.md#how-long)).

The closest we found is one agency's account of one of its own clients (who paid: not stated), a new
financial adviser's business: Perplexity named it on day 21 after the domain was registered, Gemini on day 24 and
ChatGPT on day 27. The agency itself writes that "not every new business can replicate this exact
timeline"
([Bili AI, Mar 2026](https://bili-ai-nextjsnl-p.netlify.app/blog/how-we-got-a-brand-new-business-recommended-by-ai-in-under-30-days)).

## Our own timeline

This guide is our test. From launch day, we record here when each search engine and AI assistant
first visits, lists and cites it, as far as we can see it, together with everything we do to be found: the [Search Console](/glossary/#search-console) and
Bing submissions, [IndexNow](/glossary/#indexnow), and every link we place. A gap stays a gap; we never fill it with a zero.

One honest limit: this guide lives at guide.croftweaver.com, a new address on a domain that already
exists, not a brand-new domain.

| Date | What we did, and what happened |
|---|---|
| 9 November 2026 | The guide went live. We gave Bing its [sitemap](/glossary/#sitemap), and linked the guide from the menu, the footer, one page and the [llms.txt](/glossary/#llms-txt) of croftweaver.com. Google showed it in its search results the same day, 7 times. |
| 10 November 2026 | We linked the guide in the text of croftweaver.com's home page, from the Croftweaver page of genai-wednesday.de, and in Croftweaver's own instructions on GitHub. |
| 14 November 2026 | Bing read six pages. Its daily record starts on 13 November, so we can't see earlier visits. |
| 18 November 2026 | The first click from Google. The second came on 11 December. |
| 23 November 2026 | Perplexity returned the guide's home page among its sources, for a question about Croftweaver, which publishes this guide. We can't tell whether its answer used the page. |
| 2 December 2026 | We added a page about moving a website, and linked it from croftweaver.com. |
| 3 December 2026 | We submitted all 19 pages to Bing. |
| 6 December 2026 | Bing first reported a page of the guide in its index. |
| 31 December 2026 | Google lists 17 of our 19 pages. Bing listed 14 the day before. |

**So far:** Google showed the guide on its first day. Bing first
reported a listed page after 27 days.

Being listed isn't being visited. From 2 to 29 December, Google showed our pages 645 times and sent
one click. On average they stood at about place 44.

**Not in our records:** on 31 December, Search Console listed no sitemap submitted for this guide, and
the guide had no IndexNow key. Our [robots.txt](/glossary/#robots-txt) names the sitemap.

**What we don't know:** when the AI companies' crawlers first came, because we have no dated record
of it. And whether AI assistants cite this guide for the questions it answers: we haven't tested that
yet. The Perplexity line comes from a weekly check about Croftweaver, not about this guide.

Sources: Google Search Console, [Bing Webmaster Tools](/glossary/#bing-webmaster-tools) and our own weekly AI check, read on 31 December
2026. Croftweaver's own site has a log like this too: [its case study](https://croftweaver.com/case-study).

## What you can do to be found sooner

We suggest:

- **Tell Google directly.** In [Search Console](/glossary/#search-console), inspect your home page
  and request indexing. Google's caution: "Submitting a request does not guarantee that the page
  will appear in the Google Index" ([Google](https://support.google.com/webmasters/answer/9012289)).
- **Tell Bing.** Add your site to [Bing Webmaster Tools](/glossary/#bing-webmaster-tools), and use
  [IndexNow](/glossary/#indexnow) if your website tool offers it.
- **Get a few links.** From your listings, partners, local associations. Without links, Google might
  not discover your pages (above).
- **Keep the door open.** Check your [robots.txt](/glossary/#robots-txt) and host settings: [AI crawlers](/ai-crawlers/).

## Questions

**My site is a week old and ChatGPT doesn't know it. Is something wrong?**
Not necessarily. In MaxAEO's figures the median for ChatGPT was 11 days, and that was for new pages
on existing sites (above).

**Can I pay to be found faster?**
Not on Google: "Google doesn't accept payment to crawl a site more frequently, or rank it higher"
([Google, Dec 2025](https://developers.google.com/search/docs/fundamentals/how-search-works)).

---

Checked on 3 November 2026. Our own timeline: 31 December 2026.
