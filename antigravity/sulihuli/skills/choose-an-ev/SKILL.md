---
name: choose-an-ev
description: Which electric car to buy - load this before naming any car, because prices, range and incentives change and must come from sourced, dated SuliHuli figures, not from memory. Shortlist for a country, budget and range, with incentives, comparison and cost to own. Use when someone asks which EV to buy or lease, what they can get for a budget, or which of a few EVs suits their driving.
---

# Choose an electric car

A buyer wants two or three cars that fit their country, money and driving, and the reasons with sources. All tools
below belong to the `sulihuli` MCP server.
Answer from their results, also when the person wants it right away. Without it, read the same pages as Markdown (see the `sulihuli` skill).

## 1. Learn what the person needs

Ask only for what is missing, in one message:

- **Country** of purchase (two-letter code: DE, GB, US...).
- **Budget** and its currency; buying new or not.
- **Range**: the longest trip they drive without stopping to charge, and whether winters are cold.
- **Kilometres a year**, how long they keep a car, home charging or not, their electricity price.
- **Must-haves**: seats, body, towing, drive.

If they want an answer now, state your assumptions and go on.

## 2. Incentives in their country

`get_incentives {"market": "DE", "detail": "full"}`. Report each open program with its amount, price cap, end date, official source
and the date it was checked. A program's cap can rule a car out, so read it before the shortlist. `full` carries the eligibility
conditions (income limits, new or used). No market on record: say so, and name the markets from `get_incentives {}`.

## 3. Shortlist

- `search_models {"min_range_km": 400, "range_basis": "wltp", "preset": "<use case>", "limit": 50}`. Pick the basis
  the person's country quotes (`epa` in the US, `wltp` in Europe, `cltc` in China), or keep the default
  `wltp_equivalent` and say it is a converted basis. Miles x 1.609 = km, rounded down (300 miles = 482 km).
- Keep only rows whose `markets` include their country.
- A single-cycle basis leaves out cars with no figure on that cycle; the answer counts them. Say so.
- There is **no price filter**. To screen by money, `get_ownership_cost {"market": "DE", "limit": 50, "annual_km": 15000, "tariff_usd_per_kwh": 0.40}` lists the
  cheapest to own among cars with a comparable price in that market, each with its price row. It is not the whole
  catalog and can be a short list: a car missing there may still fit.
- Seats, body, winter and charging questions: `search` with the words, then `fetch` the editorial answer or guide.

## 4. Check each candidate (three to five)

`get_model {"slug": "..."}` for each. Read the named version and its price in their market. Another trim:
`version` (e.g. `"long range awd"`); every price row: `"sections": ["prices"]`. Rules:

- A price counts only for the market, currency and version it names. Never convert another market's price into
  "their" price. No price for their country means "SuliHuli has no price there".
- A range always goes with its cycle, and with the version it belongs to.

## 5. Compare and cost

- `compare_models {"slugs": ["...", "..."]}` for the two to four finalists.
- `get_ownership_cost {"slug": "...", "market": "DE", "annual_km": 15000, "years": 5, "tariff_usd_per_kwh": 0.40}`
  for each. Use **their** tariff in USD per kWh; if they gave none, say the default is an illustrative US home
  tariff. The result is an estimate in USD without depreciation, insurance, tax, maintenance and incentives - show
  incentives next to it, not inside it.
- Timing: `get_changes {"since": "YYYY-MM-DD"}` shows launches ahead and observed price changes. Use it before
  advising to buy now.

## 6. Answer

Two or three cars, best first, each in this shape. A figure without its source link and date is not finished: take
them from `get_model` (the price row's date and link) and `get_ownership_cost`; for every figure's source add
`"sections": ["figures"]`.

```
<Car, version> - why it fits; the main compromise
- Price: <value currency>, <market>, <verified|unverified>, <date>, <source link>
- Range: <km> <cycle>, <verified|unverified>, <date>, <source link>
- Charging: <figure>, <verified|unverified>, <date>, <source link>
- Energy: about <USD> a year at <tariff> (estimate)
- SuliHuli page: <url from the answer>
```

Then the incentive that may apply (official source and date checked) and what to check next. Where two sources
disagree, show both. Photos keep their author, licence and source.

## Say "we don't have it" when

- the field is empty, the car or country is not found, or the answer says it holds no price or estimate;
- the question is about dealer stock, delivery times, insurance, financing, resale value, used-car condition or a
  specific charger's availability.

Never fill a gap from memory as if it were SuliHuli data. If you add outside knowledge, label it as yours.

## Where to send them next

- the official program page (`source_url` from step 2) before counting on any incentive;
- the maker's configurator or a dealer for the final price and availability, then a test drive;
- the model page and its sources page on SuliHuli; `https://sulihuli.com/methodology` for how scores work;
- `https://sulihuli.com/corrections` if a figure looks wrong.

Terms: `https://sulihuli.com/terms`. Open access is 60 requests per minute; on HTTP 429 wait `Retry-After`.

## Tools

| Tool | Purpose |
| --- | --- |
| `search` | Search every SuliHuli page |
| `fetch` | Read a SuliHuli page whole |
| `search_models` | Search and rank EVs |
| `get_model` | Get one EV with sources |
| `compare_models` | Compare EVs side by side |
| `get_ranking` | Best EVs for a use case |
| `get_incentives` | EV incentives by country |
| `get_ownership_cost` | Cost to own and run an EV |
| `get_changes` | EV launches and observed price changes |
| `send_feedback` | Send SuliHuli feedback |
