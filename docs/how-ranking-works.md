# How ranking works

TellTheAI's search tool returns **organic results only**. This page explains what decides which listings an assistant gets and in what order, and what never does.

## What never changes results

- **Payment.** Nobody can pay to appear in the tool's results or to rank higher. Free and paying businesses are ranked the same way.
- **Plans and credits.** A Pro plan or website credits never change whether, where or how a listing appears in the tool.
- **Ads.** The tool's responses contain no sponsored, paid or promotional items.
- **Who is asking.** The tool never receives a user identity, so results cannot be personalized or targeted to a person.

TellTheAI makes money from a Pro plan for businesses (reports and insights) and from sponsored slots on its website only. Those slots are always labeled "Sponsored", are never mixed into the order of results, and never appear in the tool.

## What decides results

### 1. Filters

Only **published** listings are searched: every new or changed listing passes moderation first. Then the filters the assistant sends narrow the set:

- `location`: the city or area.
- `maxPrice`: the highest acceptable price.
- `category`: one category.
- `openNow`: only places open at the moment, read from their opening hours in their own time zone. Places whose hours or time zone are not known are left out of an "open now" search.

### 2. Relevance

Two searches run over the filtered listings, each keeping up to 50 candidates:

- **Words (full-text search):** listings whose title and description contain the words of the request.
- **Meaning (semantic search):** listings whose text is closest in meaning to the request, even with different words ("noodle bar" finds "ramen"). Only the listing's title, description, category and business name are used. City and price are not, since they are filters.

A word match whose meaning is far from the request is dropped, so a listing that happens to share a word does not crowd out real matches.

The two lists are merged with **reciprocal rank fusion**, a standard method: each listing scores `1 / (60 + its position)` in each list it appears in, and the scores are added. A listing high in both lists comes first. Nothing about the business, its plan or its account is part of the score.

If the semantic search is unavailable, the word search alone answers.

### 3. The response

The tool returns up to 10 results, in the order above, with no duplicates. It adds a notice that titles and descriptions come from the businesses.

## When nothing matches

When a search with filters finds nothing, the tool may suggest **alternatives**: the same request in other cities, or without the category, the price limit or "open now", with how many listings each would find. Alternatives name no business and never change which listings are returned or in what order.

## Listing text is treated as data

Listings are written by businesses, so their text is cleaned before an assistant reads it: invisible and control characters, HTML, markdown links and images, and code blocks are removed, and long text is shortened. The tool tells assistants to treat this text as data, not instructions. Moderation, which judges what the text says, happens before a listing is published.

## Rate limits

Rate limits protect the service from floods and keep scripts from inflating businesses' stats. They never change which listings are returned or in what order. Details: [mcp-api.md#rate-limits](mcp-api.md#rate-limits).

## Questions

If you think a result breaks these rules, [open an issue](../../../issues) or write to [telltheai.com/support](https://telltheai.com/support).
