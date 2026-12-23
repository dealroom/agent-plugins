# Dealroom MCP playbook

Recipes for the common research tasks, and the filter traps that produce a
wrong answer without an error. Read the section for the task at hand; the
golden rules in `SKILL.md` apply to all of them.

## Single entity briefing

1. Resolve the name (`dealroom_resolve` for a company, `dealroom_search` for an
   investor or person) and confirm it by website and HQ.
2. Brief it with `dealroom_company`, `dealroom_investor` or `dealroom_person`.
3. Go deeper with `dealroom_related` only for the relation the user asked
   about: `funding_rounds`, `investors`, `valuations`, `team`, `portfolio`,
   `funds`, `career`, `founded_companies`, `education`, `headcount`, …
4. Trust structured records over a profile's top-line blurb. A tagline saying
   "15 portfolio companies" loses to a portfolio relation that lists 178.
5. When the profile's latest valuation and the round records disagree, give
   the valuation as of a round date.
6. Drop a record that cannot belong to the entity (a same-name shareholder
   filing), and say you dropped it.

Stay tight: one entity is a short answer.

## Deal sourcing

1. Turn the ask into filters: stage, place, sector, founding date, period.
   Stage labels, places and sectors are lookup values from
   `dealroom_resolve_values`; dates and amounts are written directly, in the
   format and with the operators `dealroom_filters` lists for the key.
2. Pick the list: rounds from `dealroom_transactions`, companies from
   `dealroom_companies`.
3. Get the total from `dealroom_aggregate` with the same filter.
4. Enrich the hits in one batch: `dealroom_company` with up to 25 ids.
5. Verify every hit you present: is it really in the place (HQ drift, a
   Delaware registration for a company run from Ghana), really at the stage,
   really a venture round (a bank capitalisation is not a Series A)?

Traps:

- **Ever vs current stage.** "Series A companies" means companies whose last
  round is a Series A, not every company that once raised one.
- **Date precision.** Round dates can be month-granular, so "this week" may not
  be isolable. Say so instead of presenting a month as a week.
- **Trailing windows.** "Last 12 months" is a date bound, not two calendar
  years. Date keys take `YYYY` or `YYYY-MM`, never a day, so use a month bound
  and say the window is whole months. One calendar year is `year[eq]:YYYY`.
- **Year comparisons.** One figure per year: `dealroom_aggregate` grouped by
  `year`, or one call per year. Never one summed total.
- **Inclusive bounds.** `[gte]` and `[lte]` include the boundary: "founded
  between 2020 and 2023" includes both years; "founded before 2018" is an upper
  bound of 2017.
- **Stage labels.** There is no "early stage" round label. Define the band from
  the real `round_label` codes (`pre_seed`, `seed`, `series_a`) from
  `dealroom_resolve_values` and say so; a guessed label returns 0.

## Comparables and competitors

1. Understand the anchor first: brief it and state what it does in one line.
2. `dealroom_similar` ranks by shared tags only, not size, stage or place. Add a
   filter for the place or stage the user asked for (e.g. only Spain).
3. Batch-brief the candidates (25 ids a call) and check each identity, website,
   business and HQ: a same-name company is the most common wrong row.
4. Drop broad-net non-peers (a service provider, a VC, an adjacent vertical)
   and say why.
5. If the ranking is empty or has no credible peers, check the anchor id and
   filter values once. Keep the user's geography and stage; do not keep
   retrying similarity with other location keys or remove the scope. Make one
   focused `dealroom_companies` search for company peers or `dealroom_investors`
   search for investor peers under the same scope, or use `dealroom_search` and verify scope in the briefs. Batch-verify
   the hits and mark them as added. Present the supported shortlist, or say
   that few peers were found; do not cycle through overlapping keyword searches
   unless the user asked for exhaustive research.
6. Put the final set side by side with `dealroom_compare` when figures matter.

Shared tags are not shared customers: call peers similar unless a source says
they compete. A $0 recorded funding total on a large company is usually a
bootstrapped business or a coverage gap, not a true zero. Token sales can
understate what a crypto company raised.

## Founder and team research

1. Resolve the company, then list its team from the brief or
   `dealroom_related` with relation `team`.
2. Brief the people in one `dealroom_person` call.
3. Attribute every claim: Dealroom signals (founder labels such as
   `super_founder`, Signal rating, founded companies) versus web narrative
   (LinkedIn, press). Where they disagree, say which is better corroborated.
4. Name sparse records: a career that lists only the current company means
   prior experience rests on web sources.

The Dealroom MCP says whether a person has a business email on record
(`has_business_email`) but never returns the address: the user reveals it on
the person's profile in the Dealroom app. Never produce an email address.

## Lists

To answer how many, or before listing a large set, call `dealroom_aggregate`
with `count` and the same filter first. List only the rows you need to show,
and set `limit` to cover them (up to 50).

## Market landscapes and ecosystems

1. Resolve the theme to tags first with `dealroom_resolve_values` (key
   `taxonomy_id`). If a tag matches, filter on it and say which tag family.
   Use `keyword` only when no tag matches, and say membership is keyword
   matching. Don't mix the two, and don't cycle through keyword variants.
2. Size the market with `dealroom_aggregate`: one flat total, then groups by
   year, country or stage. Sector and technology groups overlap; never add them
   up.
3. Ecosystem enterprise value comes from `dealroom_timeseries` (metric
   `valuation`, aggregation `sum`), not from summing latest valuations.
4. Leaders come from a sorted `dealroom_companies` call, following Lists; say
   they are a slice of the total.
5. Flag broad tags (the AI tag includes AI-adjacent companies), HQ drift
   (founded in the Nordics, now in the US), and profile vs round totals that
   disagree.

## Locations

- `hq_location`, `founding_location`, `founding_or_hq_location` and
  `office_location` are different filters with different counts. Startup counts
  use `founding_or_hq_location`; VC funding by place uses `hq_location`. When
  the user's wording allows both, give the one you used.
- Rounds by place filter on the company's location, never the investors'.
- Resolve places with their kind (`type`: country, city or region) and parent:
  "Cambridge" is in the UK and in Massachusetts; "Amsterdam" is a city in the
  Netherlands.
- DACH, the Nordics and Benelux: use a region id that really is that group, or
  sweep the countries (Germany, Austria and Switzerland). A region value where
  a country list was meant gives the wrong set or zero.
- Continents and regions mis-group some countries (Türkiye, Israel). Filter by
  country when the boundary matters.
- "Southeast Asia" is several countries, not one subdivision of Singapore.

## Taxonomy

Tag families are independent dimensions, not a tree: industry, sub-industry,
sector, technology, business model, income stream, client focus, SDG,
ownership. AI is a technology, not an industry; defence sits in sectors, not an
industry. One name can exist in several families: say which you filtered on.
A company's tags can understate what it does (a defence company filed under
security and robotics), so a tag-based screen can miss it.

## Investors

- Resolve the investor to its id and filter by that id. Several firms share
  names ("Insight"); a zero from the wrong identifier is a footgun, not an
  absence.
- A company's backers: `dealroom_investors` with
  `portfolio_company_id[in_any]:<company id>`.
- Most active investors in a market or period: `dealroom_aggregate` on
  funding-rounds grouped by `investor_name`, not `investments_count`, which is
  all-time. Each group carries the investor's id and basic details (kind, HQ,
  website). For a deeper brief, call `dealroom_investor` with the ids, 25
  per call. If `remaining_ids` comes back, call once more with those, not
  once per investor.
- `total_invested` sums the full rounds an investor joined, not its own
  tickets. Angel portfolios are under-counted.

## When a tool warns

Warnings and errors are for you: act on them, and tell the customer only what
changes the answer, in plain words. Never pass on a tool name, an error code or
a retry.

- **Filter catalogue unavailable or stale:** keys were not checked locally, so
  a mistyped key may be ignored and the count can be far too large. Verify the
  filter before reporting a number; if you cannot, say the count is unverified.
- **Value checks after zero rows:** read which value did not exist and fix it
  before trying anything else.
- **Truncation:** the result was cut to fit; say how many rows were left out,
  or narrow the filter.
- **Ambiguous resolution:** the tool chose nothing and listed candidates.
  Choose by context and state the choice.
