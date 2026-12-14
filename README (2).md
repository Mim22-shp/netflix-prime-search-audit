# Search & Discovery Audit: Netflix vs. Prime Video

## Objective
Evaluate search relevance, autocomplete behaviour, typo tolerance, metadata completeness, and content discovery workflows across **Netflix** and **Prime Video** in India, translating QA findings into prioritized growth marketing actions.

## Method
- **Test Environment:** Android Mobile Apps (Netflix & Prime Video) | **Region:** India | **Audit Date:** December 14, 2026
- **Search QA (`Test_Queries` & `Results_Log`):** 15 structured queries across 5 user personas (*Parent*, *Typo Typer*, *Mood Searcher*, *Fan*, *Regional Viewer*) run on both platforms (30 total searches). Autocomplete was tested using the first 3–4 characters.
- **Scoring Rubric:** `2` = High relevance / exact intent match, `1` = Partial relevance / missed filter, `0` = Irrelevant or failed query (maximum score of **30** per platform).
- **Metadata & Matching (`Metadata_Audit` & `Match_Sheet`):** Audited 6 metadata fields (*Genre, Language, Cast, Description, Maturity Rating, Tags*) across 10 shared titles on both platforms, joined via `CONCATENATE` composite keys and `VLOOKUP`.
- **External Demand & Actioning (`Keyword_Trends`, `Issue_Log`, `Marketing_Tracker`, `Dashboard`):** Tracked 12-month Indian Google Trends data across 8 entertainment keywords, logged 9 reproducible QA issues by severity, and mapped findings to 5 prioritized Growth Marketing actions with an executive Pivot Table & chart dashboard.

## Files in This Repository
- `Search_Audit_Workbook_Final.xlsx` — 8-tab Excel workbook covering query logs, metadata audit, `CONCATENATE`/`VLOOKUP` matching, Google Trends analysis, QA issue log, marketing action tracker, and summary dashboard.
- `README.md` — Project overview, methodology, key findings, and limitations.

## Key Findings
- **Netflix edges ahead on search relevance (86.7% vs. 80.0%), while Prime Video leads on speed and autocomplete:** Netflix scored **26/30** (avg `1.73/2.00`), outperforming Prime Video (**24/30**, avg `1.60/2.00`) on *Typo Typer* (`1.67` vs. `1.00`) and *Mood Searcher* (`2.00` vs. `1.67`). However, Prime Video delivered **2.3x faster average load times** (`0.63s` vs. `1.47s`) and higher autocomplete coverage (**60.0%** vs. **46.7%**).
- **Regional & mixed-language search is the biggest gap on both platforms:** *Regional Viewer* was the lowest-scoring persona overall (Netflix `1.00`, Prime Video `1.33`). Both platforms scored `0/2` on `"hinglish web series"`, and Netflix logged 2 High-severity issues—including surfacing TV shows instead of movies for `"comedy hindi movies"` and returning irrelevant results for Hinglish queries—even as Google Trends shows rising Indian web series demand peaking in Dec–Jan.
- **Prime Video leads in mobile metadata completeness (96.7% vs. 85.0%):** Across 10 shared titles, Prime Video achieved **10/10** tag completeness and only missed `Maturity_Rating` on 2 titles, whereas Netflix missed `Language` details on **7/10** titles on the mobile detail view (plus `Tags` on *Peppa Pig* and `Maturity_Rating` on *The Dark Knight*).

## Limitations
- **Small Sample Size:** Findings are based on 15 test queries (3 per persona), 10 shared catalog titles, and 8 Google Trends keywords.
- **Point-in-Time & Region-Specific:** Results reflect catalog availability, licensing, and search rankings in **India** on **December 14, 2026**, and may shift with catalog rotation or algorithm updates.
- **Single Device & Personalization Bias:** Testing was conducted on Android mobile apps under active user profiles; search rankings and load times may vary across web/TV clients, network conditions, and account watch histories.
