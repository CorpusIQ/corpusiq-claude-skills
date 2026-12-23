---
name: corpusiq-search-visibility
description: Use when asked why a site does not rank, why traffic dropped, which pages are stuck on page two, or whether AI assistants cite the brand. Works from the site's own Search Console and analytics data through CorpusIQ.
---

# Search visibility with the site's own numbers

Most SEO answers are plausible and unsourced. An assistant says the page needs more backlinks, a better title tag and internal links, and every one of those may be true on any page in the world. That is a horoscope, not an audit.

This skill replaces the horoscope with the site's own search data. Every finding carries the query, the page, the position and the date window it came from.

## When to use

Use for: ranking questions, traffic or impression drops, pages that never leave page two, a content plan that should be driven by real queries, an AI visibility check before a launch, and any request of the form "why is this page not working".

Do not use it for link building outreach, or for site speed and Core Web Vitals, which come from a different data source.

## Procedure

1. Fix the question and the window. "Why is traffic down" is not answerable. "Which queries lost clicks between these two date ranges, on which pages" is. Default to comparing the last 28 days against the previous 28.
2. Pull the search data through CorpusIQ, not from memory: Search Console for queries, pages, clicks, impressions, position and click through rate, and GA4 for what happens after the click. Read both, because a page can hold its position while losing clicks and a page can hold its clicks while the traffic turns to non-buyers.
3. Separate the three failure shapes, because each has a different fix:
   - High impressions, low position, for a query the page is relevant to: the page is not good enough or not specific enough. Rewrite toward that query.
   - Good position, low click through rate: the title and description do not match what the query promises. Fix the promise, not the ranking.
   - Ranking for the wrong queries: the page is optimised for something the buyer does not search. This is a positioning problem wearing an SEO costume.
4. Name the pages stuck on page two, with their queries. These are the cheapest wins in the account and they are specific: usually a sub-intent that needs its own section or page.
5. Check whether AI assistants cite the brand for the questions the business wants to own. Ask the assistant the buyer's real question, then ask whether the brand or a competitor appears. A citation is a distribution event, not a ranking.
6. Write one recommendation per finding, each with the change it requires and the metric that will move. If the change needs a connector that is not connected, say so.

## Rules

- Never state a ranking, a traffic number or a click through rate without saying which source and which date window it came from.
- A prompt cannot move a page to position one. If asked to, say plainly that rankings are earned and only the inputs are controllable.
- Never compare a partial month against a full month. Unequal windows produce false drops.
- Never estimate search volume in place of pulled volume. If the volume tool is not connected, mark the figure unknown.
- Do not recommend backlinks from a ranking gap alone. The data shows position, not cause.
- Every external link in the output points at the user's own property or a public data source. No invented case studies.
- External retrieval is read-only. Configuration changes to the user's own accounts are named as actions for the user, never performed silently.

## Output shape

1. The question and the two date windows.
2. What the search data shows, one table: query, page, clicks, impressions, position, change.
3. The failure shape, named as one of the three above, with the evidence for it.
4. The page two list, with the query and the position, ordered by lost impressions.
5. What happens after the click, from analytics.
6. Whether AI assistants cite the brand for the two most valuable queries, with the date asked.
7. One recommendation per finding, each with its metric and its owner.
8. What is unknown, and the connector that would answer it.

## Setup

CorpusIQ account at https://www.corpusiq.io (30-day trial, no credit card). Add the remote MCP connector in Claude: https://www.corpusiq.io/mcp/mcp-server-for-claude. Connect Search Console and your analytics property, then ask the question in plain words.
