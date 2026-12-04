---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | site pages, FAQ answers and case cards in the Next.js RSC payload | curl of the raw HTML: 26 fetches, every buyer page in it, en and es included | none |
| 2026-11-27 | company | LinkedIn company page, YouTube, Instagram | Firecrawl scrape: LinkedIn as a data-provider record of 2026-11-12, not the live page | none |
| 2026-11-27 | company | founders' LinkedIn IDs | Firecrawl `fullenrich` people/match, 3 credits | none |
| 2026-11-27 | competitors | competitor sites, help centres, third-party reviews | Firecrawl scrape 5, Exa search 7, Exa fetch 1, curl 21 | Toptal and Malt answered 403 to curl; Achrome a JS shell to curl, rendered by Firecrawl; malt.it a domain for sale, malt.com/it-it a 404 |
| 2026-11-27 | audience | client lists, job ads, founders' posts | Exa search 5, curl 5; Firecrawl jobs_search returned nothing | none |
| 2026-11-27 | audience-deep | job ads, role profiles, procurement documents, advisers, reviews | Exa search 10, Firecrawl search 7, Firecrawl scrape 4, jobs_search 3, curl 4 | Reddit threads seen as Firecrawl search excerpts only, one scrape refused |
| 2026-11-27 | narrative | Meta Ad Library by the quoted domain, IT and ES; LinkedIn Ad Library | Chrome, Playwright held by another chat: about 34 Meta ads in Italy, 7 in Spain, 0 on LinkedIn | Sifted's page through Exa |
| 2026-11-27 | voice | stylesheet, press kit, posts | curl 11 and 1 download, Firecrawl branding 1, Exa 5 | the LinkedIn company page as a provider record with no posts; posts read from Exa |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
