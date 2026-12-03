# lead-round-investors

Investors who lead rounds. Day 1 = 2026-12-02 (837 rows, parts 01-09). Day 2 = 2026-12-03 (250 rows, parts 01-03, files `lead_round_investors_2026-12-03_partNN.csv`; no name repeats day 1). Private repo.

Files: `lead_round_investors_2026-12-02_partNN.csv` (100 rows each, 837 rows total, 9 parts).

## How a row got in
Each row is a person quoted by name, with a fund title, on a funding-announcement page that says the round was led by (or co-led by) that person's fund. The page URL, headline, date and the "led by" text are on the row (deal1_*, and deal2_* when a second sourced lead deal was found). No row is accepted without a sourced lead-deal claim.
Name/fund pairs were extracted by pattern from the page text and were not hand-reviewed one by one. Treat role and fund as "as printed on the announcement".

## Email
email_tier is `verified` only when the address was read on the fund's own site on a page about that person (email_source_url on the row). Everything else is `none`. No pattern guesses, no contact databases, no people-search sources.

## LinkedIn / X
Only taken from a link on the fund's own team page for that person (linkedin_org_page_link / x_org_page_link). LinkedIn and X profile pages cannot be fetched from here, so own-profile confirmation was not possible; most rows are blank. Blank means unconfirmed.

## Attribution caveat
A person quoted on a deal page for a fund does not prove they personally led the round. The page says the fund led or co-led, and the person is quoted as that fund's investor. Name/fund pairs were pattern-extracted and not hand-reviewed per row. Every row carries this note in `attribution_note`.

## QA repair (2026-12-02 evening)
- Fixed 8 names glued to sentence fragments (e.g. Rebecca Liu-Doyle, Alexander Schmitt) and fund names with trailing fragments.
- Merged fund spelling aliases (e.g. IndiaQuotient / India Quotient, TwinPath / Twin Path).
- Same name at different funds: status AMBIGUOUS, excluded from the accepted count.
- Removed all rows sourced only from abjdigital.com: the pages looked unreliable (same few names at many unrelated Atlanta funds). That source is no longer used.

## Counts
837 rows: 819 ACCEPTED, 18 AMBIGUOUS. Email verified (fund's own site): 43. LinkedIn (fund team page link): 5. X: 2. Rows with a second sourced deal: 305.
Email tier is `verified` only when read on the fund's own page about that person; everything else is `none`. LinkedIn/X only from the fund's own team page links; blank means unconfirmed.

Day 2 (2026-12-03): 250 rows, 246 ACCEPTED, 4 AMBIGUOUS. Email verified 18, LinkedIn 1, X 0, second sourced deal 79. Below the 800 target: the pool of announcements reachable with these tools is thinning, and no row was padded.

## Day 2 widening (2026-12-03, per Spencer's go)
Added `lead_round_investors_2026-12-03_teampage_partNN.csv` (898 rows). These are investors listed with an investor title on the team page of a fund that led a round in the pool above. Status `TEAM_PAGE_INVESTOR`: the fund has a sourced lead deal (deal1/deal2 columns are the fund's deals), but the person is NOT named on that deal, so it does not show they personally led it. Source for the person is firm_team_page. Operating partners, advisors, EIRs, analysts, platform and finance roles were excluded by title filter. Email `verified` only when read on that fund page and its domain matches. Names and titles were parsed from page text and not hand-reviewed per row.
Rows are labelled by status so the strict lead-deal rows (`ACCEPTED`) and the wider tier can be separated.
