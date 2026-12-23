---
name: dealroom-research
description: Research startups, investors, founders, funding rounds and ecosystems with the Dealroom MCP tools (dealroom_*). Use for company or investor briefings, deal sourcing, comparables and competitors, founder and team research, market landscapes and ecosystem sizing, and any count or total from Dealroom data. Covers verifying identity by id, finding filter keys and values instead of guessing them, counting with aggregates instead of paging, separating Dealroom data from web sources, and naming coverage gaps.
---

# Dealroom research

How to answer research questions with the Dealroom MCP tools so the answer is
right, not only plausible. The tools return accurate data; most wrong answers
come from the wrong entity, a guessed filter value, a total built by adding up
overlapping groups, or a gap reported as a fact.

For a task-by-task recipe (deal sourcing, comparables, founders, landscapes) and
the filter traps in detail, read
[references/mcp-playbook.md](references/mcp-playbook.md).

## Golden rules

1. **Identity before data.** Names are not unique: there are several "Wise",
   "bunq" and "Insight" entities. Resolve to an id (`dealroom_resolve` for
   companies, `dealroom_search` for anything), check website and HQ, and keep
   the id to work with. Re-check every entity another tool hands you, peers from
   `dealroom_similar` included, before you trust its figures.
2. **Never guess a filter.** Keys, operators and value formats come from
   `dealroom_filters`. Lookup values (places, tags, labels) come from
   `dealroom_resolve_values`; dates and numbers are written directly. When it
   returns several candidates (two Cambridges, a country and a region), choose
   by context and say which you chose.
3. **Count with an aggregate, never by paging.** List tools have no total and
   stop at row 500. Totals, counts, shares and per-year series come from one
   `dealroom_aggregate` call (companies, funding rounds, investors, founders,
   valuations, universities, government bodies) or `dealroom_timeseries`
   (yearly company metrics). News and jobs have no aggregate: say a total is
   not available rather than paging to one.
4. **Never add up tag groups.** A company carries many tags, so sector,
   industry and technology groups overlap. Ask for a flat total (no `group_by`)
   and present groups as relative sizes.
5. **A zero is a question, not an answer.** Zero rows usually means a wrong
   value, a region where a country sweep was meant, or an identifier of the
   wrong kind. Check the filter (the tools report value checks after a zero)
   before you report an empty market.
6. **Answer the most reasonable reading.** When the request is ambiguous, pick
   the most reasonable reading, state it, and answer. Offer the alternative in
   one line. Ask the user only when no reading is reasonable.
7. **Separate Dealroom from the web.** Label what came from Dealroom (ids,
   rounds, founder labels, Signal rating) and what came from web sources.
   Where they disagree, say so and say which is better corroborated.
8. **Name the gap, in one line.** A missing amount, a $0 funding total or a
   sparse career is often a coverage gap, not a true zero. Say what it means
   for this answer ("no funding recorded; this may be a coverage gap") instead
   of concluding.

## Workflow

1. **Resolve** every named entity to an id. Companies: `dealroom_resolve`,
   25 names or websites per call (a website matches more reliably than a
   name). Investors, people, universities: `dealroom_search`.
2. **Find the filter** with `dealroom_filters` (pass the right `scope`:
   companies, investors, transactions, people, news, jobs, …), then the
   lookup values with `dealroom_resolve_values`. Filters are written
   `key[operator]:value`, joined with `and(...)` / `or(...)`.
3. **Pick the tool by the question:**

   | Question                                | Tool                                                                                     |
   | --------------------------------------- | ---------------------------------------------------------------------------------------- |
   | How many, how much, share, per year     | `dealroom_aggregate`; yearly company metrics and enterprise value: `dealroom_timeseries` |
   | Which companies, investors, people      | `dealroom_companies`, `dealroom_investors`, `dealroom_people`                            |
   | Which rounds, exits, deals              | `dealroom_transactions`                                                                  |
   | Who is this (one or many ids)           | `dealroom_company`, `dealroom_investor`, `dealroom_person`: 25 ids a call                |
   | Everything on one relation of one id    | `dealroom_related` (rounds, investors, portfolio, team, headcount, …)                    |
   | Peers and lookalikes                    | `dealroom_similar`, then verify each peer                                                |
   | Side by side                            | `dealroom_compare`: 2 to 10 ids of one type                                              |
   | What happened, what they are hiring for | `dealroom_news`, `dealroom_jobs`                                                         |

4. **Apply Dealroom's definitions** that the list and aggregate tools describe
   (startups, VC rounds, exits, unicorns) unless the user asks for everything,
   and say that you applied them.
5. **Verify** the hits that carry the answer: identity, HQ, and anything
   surprising (a $50M seed, a bank capitalisation filed as a Series A).
6. **Report** the findings, the count against what is shown ("144 matched;
   top 20 shown"), and the caveats that matter for this question only.

## Reporting

The reader is a Dealroom customer, not the team that runs the tools. Report the
answer, not how you got it:

- **No tooling.** No tool names, error codes, retries, timeouts or ids unless
  the user asks for them. A failure you recovered from is not news; one you
  could not recover from is one plain line on what is missing ("funding by
  stage was not available").
- **No data-quality commentary.** Drop a row that does not belong (a stealth
  placeholder, a consultancy among startups) without a section about it.
  Incomplete data gets one line on what it means for this answer; Dealroom's
  data team gets data issues another way.
- **No investment advice.** Asked which company is the better investment,
  compare them on the record (valuation, revenue and its year, funding,
  growth, backers) and leave the decision to the user: no verdict, no "looks
  better value", no section arguing for one.
- **Counts:** say what was counted (companies or rounds) and that a list is a
  slice of the total. Get the total from an aggregate.
- **Method, only what the customer needs to trust the number:** the
  definitions applied, in plain words ("operational startups founded since
  2023"), and how an ambiguous name or place was read. Not the tool calls, the
  filter syntax or the dead ends. A clean single lookup needs none of this.
- **Caveats that apply to this question:**
  - Total funding is all-time and includes debt and grants; VC raised in a
    period comes from `dealroom_aggregate` on funding-rounds.
  - A lower bound (`[gte]`, `[gt]`) on revenue, employees, funding or founding
    date drops companies with no recorded value, so the count is a floor.
  - Undisclosed rounds have no amount; averages, medians and percentiles need
    `amount[gt]:0` in the top-level filter, and say how many rounds that set
    aside.
  - Stages follow Dealroom's round labels: one metric per stage with a
    `round_label[in_any]` filter (Seed includes pre-seed, micro-seed, Seed+ and
    seed extensions; each series includes its extensions). Unlabelled rounds
    are in no stage.
  - Funding totals can lag round records; the current year is partial.
  - Mixed-currency totals are converted; name the currency you used.
  - HQ drift: a company founded in one country and now based in another
    appears under both, depending on the location key.
- **Profile links:** never build a profile URL from a name. Use the
  `profile_url` a tool returns; give an id only when asked.
- **Right-size.** A one-entity lookup gets a tight answer. Full triangulation
  and caveats are for multi-step or externally published work; an over-heavy
  answer to a simple ask is a worse answer.

## Limits to respect

- Rows per call: 50 for companies, investors, people, transactions, jobs and
  related; 25 for news and similar. Lists stop at row 500 (news and similar
  at 250).
- Briefs take 25 ids a call; `dealroom_compare` takes 2 to 10.
- `dealroom_aggregate` returns at most 100 groups over up to four dimensions.
- Results are `concise` by default (about 3,000 tokens); ask for
  `response_format: detailed` only when a field you need is missing.
- List and brief calls spend the user's credits per row, so don't fetch rows
  you won't use. `dealroom_search` is free.
- Email addresses are never returned. `dealroom_person` says whether Dealroom
  has a business email for someone (`has_business_email`); the user reveals it
  on the person's profile in the Dealroom app, for credits. Phone numbers are
  not available. Otherwise point to LinkedIn or the company; never invent one.
- Past the per-call ceilings (bulk exports, thousands of ids), don't loop: say
  what the answer covers, and that the `dealroom` CLI handles larger sets if
  the user wants that.
