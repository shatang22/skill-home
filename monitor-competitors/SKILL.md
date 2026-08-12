---
name: monitor-competitors
description: Monitor user-specified competitors across official websites, product announcements, blogs, changelogs, pricing and policy pages, X/Twitter, Reddit, and relevant public communities, then produce a source-linked Chinese competitive-intelligence brief. Use when a user asks to track, monitor, compare, research, or create a daily/weekly social-media and product update for one or more competitors, including recurring monitoring and changes-since-last-run reports.
---

# Monitor Competitors

Generate a current, evidence-backed Chinese brief for any competitor list supplied at runtime. Treat competitor names as inputs; never hard-code a default company set unless the user explicitly supplied one earlier in the same task or automation.

## Resolve the request

Extract:

- competitor names and any known official domains or handles;
- requested monitoring window, defaulting to the past 24 hours;
- fallback window, defaulting to the past 7 days when 24-hour evidence is sparse;
- requested channels, defaulting to official website, X/Twitter, and Reddit;
- output language and format, defaulting to the Chinese structure below.

If a name is ambiguous, disambiguate it using the user's industry context and official-domain evidence. Ask only when choosing the wrong entity would materially corrupt the report.

For recurring runs, read the automation or task memory first when available. Use the last-run timestamp and previously reported items to avoid presenting old material as new. Update that memory with the run window, key findings, limitations, and run time before finishing.

## Research each competitor

Browse the internet because recency and source attribution are essential. Research every requested competitor independently.

1. Inspect official sources:
   - homepage and product pages;
   - announcements, blog, newsroom, changelog, release notes, and status page;
   - pricing, terms, privacy, acceptable-use, and other policy pages when relevant.
2. Inspect the official X account:
   - posts within the primary window;
   - important posts in the fallback window;
   - visible engagement and notable replies or repost commentary.
3. Inspect Reddit:
   - official subreddit when one exists;
   - product-name searches across relevant communities;
   - comments as well as post bodies;
   - complaints, requests, positive outcomes, migration behavior, and recurring topics.
4. Expand to reputable news or other public communities only when they add material context or confirm a major event.

Prefer direct pages and primary sources. Use search snippets only as discovery aids whenever the underlying page can be opened. Do not infer a page change solely from a search result; compare against saved memory, dated releases, or another reliable snapshot.

Run multiple competitor searches together when supported, but preserve a per-competitor evidence trail. If X indexing is incomplete or logged-in data is unavailable, state that limitation and do not invent posts, engagement numbers, or sentiment.

## Select and classify evidence

Prioritize items published or materially updated during the past 24 hours. If insufficient, include only the most important items from the fallback window and label them `近7天补充` or with exact dates.

Label claims explicitly:

- **事实**: supported by an official page, directly observable product state, or reliable reporting;
- **用户观点**: a user's claim, experience, complaint, praise, or speculation;
- **推断**: analytical interpretation derived from cited evidence.

Never convert user claims into facts. Treat screenshots, unattributed copied notices, claims about acquisitions, ownership, regulation, revenue, outages, refunds, or data deletion as unverified until corroborated by an official or authoritative source. When a major operational warning is visible but official content cannot be retrieved, report exactly what is observable, link both the official entry point and discussion, and describe the verification gap.

Do not overgeneralize sentiment from a few comments. Note small sample sizes, promotional posts, stale caches, and suspected astroturfing. Report exact engagement only when directly visible and time-stamped; otherwise use qualitative language.

For a competitor with no material new evidence, write `未发现显著新增信息` and briefly state which channels were checked or any access limitation.

## Derive competitive actions

Convert evidence into specific opportunities across:

- product capabilities and reliability;
- pricing, credits, refunds, and cost predictability;
- positioning, proof points, and campaign timing;
- documentation, changelog transparency, support, and community operations;
- portability, data ownership, backup, migration, and service continuity.

Tie every proposed action to an observed signal. Mark strategic interpretations as **推断**. Avoid generic recommendations that could apply without the day's evidence.

## Produce the Chinese brief

Use this structure unless the user specifies another:

1. **今日重点摘要** — 3–7 cross-competitor findings, ordered by importance.
2. **分竞品动态** — one subsection per input competitor, preserving the user's order.
3. **用户评论与情绪** — organize into 正面、负面、需求/建议; identify competitor and sample limitations.
4. **竞品机会点** — actionable product, pricing, marketing, and community follow-ups.
5. **需要继续观察的信号** — concrete triggers, dates, promised releases, incidents, policy-effective dates, or unresolved claims.
6. **来源链接清单** — deduplicated direct links grouped by competitor when useful.

Place source links next to important claims as well as in the final source list. Use descriptive Markdown links, not bare URLs. Include exact dates and distinguish the primary and fallback windows near the top.

Keep the report decision-oriented. Give the most space to genuinely new, material events; do not pad quiet competitors with old background.

## Final checks

Before returning, confirm that:

- every requested competitor appears;
- every important factual claim has a direct source link;
- facts, user views, and inferences are separated;
- older fallback items are clearly dated;
- no inaccessible X or Reddit data was fabricated;
- `未发现显著新增信息` appears where appropriate;
- the source list contains no search-result links or duplicates;
- recurring-run memory is updated when applicable.
