# lead-round-investors

Investors who lead rounds. Day 1 = 2026-12-02. Private repo.

Files: `lead_round_investors_2026-12-02_partNN.csv` (100 rows each, 863 rows total, 9 parts).

## How a row got in
Each row is a person quoted by name, with a fund title, on a funding-announcement page that says the round was led by (or co-led by) that person's fund. The page URL, headline, date and the "led by" text are on the row (deal1_*, and deal2_* when a second sourced lead deal was found). No row is accepted without a sourced lead-deal claim.
Name/fund pairs were extracted by pattern from the page text and were not hand-reviewed one by one. Treat role and fund as "as printed on the announcement".

## Email
email_tier is `verified` only when the address was read on the fund's own site on a page about that person (email_source_url on the row). Everything else is `none`. No pattern guesses, no contact databases, no people-search sources.

## LinkedIn / X
Only taken from a link on the fund's own team page for that person (linkedin_org_page_link / x_org_page_link). LinkedIn and X profile pages cannot be fetched from here, so own-profile confirmation was not possible; most rows are blank. Blank means unconfirmed.

## Counts (day 1)
See COUNTS section in the first report; regenerate per day.
