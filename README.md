# lead-round-investors

Investors who lead rounds. Day 1 = 2026-12-02 (837 rows, parts 01-09). Day 2 = 2026-12-03 (250 rows, parts 01-03, files `lead_round_investors_2026-12-03_partNN.csv`; no name repeats day 1). Public repo.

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
`lead_round_investors_2026-12-03_teampage_partNN.csv` (875 rows, 257 funds). Status `TEAM_PAGE_INVESTOR`: an investor-titled person on the team page of a fund that has a sourced lead deal in the pool above. The deal columns are the FUND's lead deals; the person is not named on them. Outreach copy must not say "you led X" for this tier.
Email `verified` only when the address is a mailto/link inside that person's own card on the fund's page (name and address in the same card) and the domain matches the fund. LinkedIn/X (`*_org_page_link`) only when the link sits in that person's card and the slug/handle contains their name. Everything else is blank/none.
Excluded by title: operating partners, advisors, EIRs, analysts, HR, events, platform, finance and ops roles. Non-investment firm pages removed (e.g. Ledgebrook, Lantmännen). Rows tagged with another firm via "@" (Bonfire, Ventech/AFI) were dropped.
Repair 2026-12-03 (QA): removed 4 non-person rows (Biospring, Healthier Capital, Ledgebrook, Left Lane page-junk names), non-investor staff (BeyondSeed HR, General Atlantic events, Lantmännen HR), cleaned join-date junk in roles, re-verified every email against the page's own link in the person's card, and harvested LinkedIn/X links from 266 team pages with a browser.
Names and titles are parsed from page text and not hand-reviewed per row.


## Signal tier (2026-12-04 onward)
`lead_round_investors_2026-12-04_signal_partNN.csv` (800 rows) and `lead_round_investors_2026-12-05_signal_partNN.csv` (800 rows). Status `signal_directory`: a partner-level person at a fund, taken from the public profile on signal.nfx.com (URL in `signal_profile_url`). This is a fund-level listing. It is not evidence the person personally led a round, and outreach copy must not say they did. Every row carries that note.
Columns as printed on the profile: role, firm, location (blank when not shown), check_range (min - max as shown). Dec 4 files also have sweet_spot and fund_size.
Email: none. Signal prints no emails and none were guessed.
LinkedIn/X: taken from the link on the person's own Signal profile, and only when the profile slug contains their first or last name (label `signal_profile_link_name_match`). Blank means no link or no name match.
Profile data came from the public search index and the shared parsed Signal dump (angel-investors/nfx_shared). Signal's robots.txt crawl-delay of 8 seconds was not exceeded by this list. Deduped by name and LinkedIn slug against the sibling investor repos.

## Email audit (2026-12-04)
10 team-page emails that were not printed on their cited pages were removed. All remaining emails were re-checked against their cited page text. Two own-page emails with a nickname or initial local part are tiered `verified_own_page_as_printed` (printed exactly so on the person's page). `verified_own_bio_page` means the address is on the person's own bio page and matches the fund domain.


Signal tier update (2026-12-06): 800 more rows in `lead_round_investors_2026-12-06_signal_partNN.csv`, same rules as above. Total signal rows: 2,400.

Signal tier update (2026-12-07): 800 more rows in `lead_round_investors_2026-12-07_signal_partNN.csv`. Total signal rows: 3,200. Signal rows with an email use tier `verified_own_page_as_printed`: the address is printed on the person's own site as linked from their Signal profile, domain matches, and the local part contains their name.

Signal tier update (2026-12-08): 800 more rows in `lead_round_investors_2026-12-08_signal_partNN.csv`, same rules as above. Total signal rows: 4,000. Email track: 9 more emails verified on the person's own site (tier `verified_own_page_as_printed`), 7 on Dec 8 rows and 2 backfilled on Dec 5/Dec 6 files. Signal rows with email: 31.
