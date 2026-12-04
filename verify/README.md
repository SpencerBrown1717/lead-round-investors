# Verification (verify/)

`verify_people.py` re-checks every person in the list against public pages. It never guesses emails and never sends email.

Run it from the repo root after new daily rows land:

```
python3 verify/verify_people.py --repo . --profile lead
```

Only rows not already in `verify/lead_verification.csv` are fetched, so a daily rerun checks just the new rows. `--recheck` redoes everything; `--recheck-status unverifiable` redoes one status.

## Columns added to each list CSV
| column | meaning |
|---|---|
| verify_status | `verified`: name found today on the row's own source page (the firm team page or the deal announcement), the email (if any) is printed on that page, and the LinkedIn (if any) is linked from it. `unverifiable`: source page unreachable, name not on it today, the row's email is not printed on it, or the row's LinkedIn is not linked from it |
| verify_detail | what was checked and what was found, including whether the email is printed on its source page and whether its domain has MX records |
| verify_source_url | the page the check used |
| verified_at | date of the check |
| email_deliverability | ZeroBounce result for the address (paid, about 2 cents per email; blank if not run) |

## Dec 3-4, 2026 run (1,962 rows, 1,951 people)
- verified: 1,838
- unverifiable: 124. 56 names not on their source page today, 50 pages returned 403, 12 rows whose person checks out but whose email is not printed on the page, 6 other unreachable pages.
- corrected: 0. No row's name, firm or LinkedIn contradicted its source.
- emails: 116 on the list. 104 are printed on their source page today with a working mail domain. 12 are not on the page (7 at Betatron, Landolt, TEDCO, Venrock, Fortino and Pembroke; 5 at BeyondSeed, whose page no longer lists those names). No ZeroBounce run yet.
