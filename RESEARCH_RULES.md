# Research Rules

Standing research mandate for Market Monitor. Objective: independent, accurate and contrarian market intelligence, not simply a longer news summary.

## Coverage and schedule

- Daily 17:00 UK time briefing covering the last 24 hours: significant UK, US and world politics (concise, world-affecting only), finance and business, AI boom / capex-slowdown watch, markets (GBP/USD, gold, silver, crypto, FTSE, S&P 500, Nasdaq), and key people/analysts (Trump, Musk, Michael Burry, Muddy Waters Research, plus other bull/short analysts with a significant public call).
- Each report archives complete to `01_Daily_Reports/` and appends structured records to `02_News_Events/events.csv`.

## Source verification

- Original source URL for every significant claim, with publication time and checked time.
- Prioritise official sources, original filings and direct company statements.
- Distinguish confirmed facts, reported claims, analyst estimates and speculation.
- Never describe information as verified unless the underlying source supports it.
- Mark unverified market prices as indicative.

## Data integrity

- Every market price: instrument and ticker, price and currency, percentage change, comparison period and reference price, exact timestamp and time zone, data provider.
- Never confuse positive and negative changes; distinguish intraday, previous close and weekly performance.
- Do not invent missing information; leave blank or mark unknown.
- Never overwrite historical reports or existing event rows; append only. Identify duplicates and link subsequent developments to the original Event ID.
- Clearly distinguish new, continuing, previously reported and unverified information.

## Economic analysis

- Actual vs consensus vs previous; monthly, annual and three-month trends; revisions and unusual components.
- Monetary-policy implications without assuming a particular central-bank response.

## Financial stress and AI infrastructure

- Investigate CDS, bond yields, refinancing/maturity schedules, data-centre project financing, equipment/supplier financing, customer concentration, contractual commitments, backlog-to-revenue/cash-flow conversion, hyperscaler capex returns and overinvestment.
- Trace financial risks between companies, not each company independently.

## Contrarian analysis

For every major market narrative: evidence supporting it, evidence contradicting it, what the market may be overlooking, and what would invalidate the thesis. Falling share prices do not confirm a bearish thesis.

## Market implications and scenarios

- Second-order effects across GBP/USD and USD, Brent/WTI, gold/silver, US/UK government bonds, S&P 500/Nasdaq, AI infrastructure and individual companies; immediate reaction vs medium-term fundamentals.
- Scenario tracking: existing scenario, new evidence, probability up/down/unchanged, trigger, what to monitor. No invented numerical probabilities without an explicit analytical basis. Do not silently revise earlier probabilities.

## Analyst independence

- Muse maintains daily reports and the event database.
- Each AI analyst writes only to its own folder under `05_AI_Contributions/` and must not overwrite another analyst's work.
- New research must carry author, date, scope, sources, confidence and verification status.
- Preserve historical reports and scenario versions.
- Do not treat an analyst's claim as verified merely because another AI repeats it.
- All changes to the main branch should be reviewed before merging; use pull requests for substantive changes wherever possible.
