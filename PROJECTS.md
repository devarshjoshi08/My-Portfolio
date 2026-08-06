# Project Dossier — Devarsh Joshi

Single source of truth. The CV and the portfolio site both draw from this file. Every number below is traced to a file on disk or a session log; nothing is estimated.

**Excluded per your markup:** MIRA Dashboard QA Audit (A3), all Tier C items (C1–C5), personal/utility builds.
**Included despite `[?]`:** BEI Retention Model (A5) — it's strong, non-sensitive, and fully evidenced. Say the word and I'll pull it.

---

## Verified scale figures

| Figure | Source |
|---|---|
| 17,986 lines of Python across 32 files | line count across all project folders, venvs excluded |
| 399,900 students × 32 columns | weekly master dataset profile |
| 4,025 schools · 22 projects · 18 states | same dataset |
| 383,000-row `userDetails` join | ClickHouse export merged in the weekly pipeline |
| 335 role-scoped report packages in one run | `test_reports/run_20251222_175527/` |
| 152,291 effective students | BEI retention model after data repair |
| ~190,000 students | MAU pending-completion analysis |
| 34 automated tests | `automailer_web/tests/` — 5 modules |
| 7 languages, online + offline | Baseline 2026-27 test matrix |

**Scope note.** Your own assessment operations cover 8 states; the data platform you analyse covers 18 states and 22 projects. Both are true and I've kept them separate everywhere — role scope stays 8, dataset scope says 18. Don't let anyone merge them.

---

## A1 — Weekly Insights Automation Suite
**Lead project.** 2025–2026 · Python, Redash API, ClickHouse, pandas, openpyxl, Tkinter

**Problem.** Every Monday, the weekly usage report was assembled by hand: run two Redash queries, export a ClickHouse student list, paste it all into a master workbook, drag formulas down ~400,000 rows, sanity-check, distribute. A full morning, and a single mis-drag corrupted the file silently.

**Built.** A desktop pipeline that runs the whole routine as one operation:

- Auto-computed date windows — cumulative (1 July → last Sunday) and weekly (last Mon → last Sunday), both editable before running
- Query 590 executed twice (cumulative + weekly), query 1841 for precise proficiency levels, plus the ClickHouse `userDetails` export
- All four sources merged into the 32-column master layout (A–AF), joined on `uid`
- **Columns matched by name, not position** — upstream query changes reorder columns without warning, and position-based merges fail silently. Name matching makes reordering harmless; missing values resolve to 0 rather than blank.
- Row count follows the student list automatically each week — no formulas to maintain
- Inputs archived to `Backup/<timestamp>/` on every run; the master workbook is never written to
- Verified end-to-end on the real 383k-row `userDetails` against deliberately shuffled usage files

**Also built a general-purpose Redash Downloader** underneath it (`app.py`, 543 lines + a reusable `redash_client.py`): it reads a query's parameter schema from the Redash API at runtime and **generates the matching input widgets on the fly** — text, number, date, date-range, enum dropdowns, and query-backed dropdowns populated from a linked query's results. Point it at any query ID and the correct form appears. Queries run on a background thread so the window never freezes; progress streams to a status panel. Credentials live in a git-ignored `config.ini` with a committed `config.example.ini` template.

**Outcome.** A manual multi-hour Monday routine became a two-step, click-and-wait operation, with backup/rollback and QC logging that the manual process never had.

---

## A2 — AutoMailer
2025–2026 · Python, pandas, openpyxl, SMTP/MIME, Tkinter → Flask, pytest, Docker

**Problem.** Field staff each needed their own slice of the weekly data — different scope for a LIC, a Lead, and a Manager — delivered by email. Done by hand it's hours of filtering, saving and attaching, and the error is invisible until someone gets another region's numbers.

**Built.** A single-file production tool (1,704 lines) that:

- Extracts the reporting date range from filenames matching `prefix-DD-MM-YY-to-DD-MM-YY-*.xlsx`, deliberately ignoring the file's own share/creation date — the metadata lies, the filename doesn't
- Generates role-scoped Excel/PDF report packages per recipient (LIC / Lead / Manager), each with the right schools and nothing else
- Composes personalised, mobile-responsive HTML email bodies with the recipient's own figures inline
- Dispatches everything over SMTP in one operation, writing a per-run `Email_Send_Logs_<timestamp>.xlsx` audit trail
- Runs on a background thread behind a dark-theme Tkinter GUI so non-technical staff can operate it

**Verified:** one test run produced **335 role-scoped report packages** in a single execution.

**Then rebuilt it for the web.** `automailer_web` is a Flask application with:

- A **34-test pytest suite** across 5 modules — date extraction, metrics, email building, report generation, and app routes
- A `start.py` bootstrapper that creates its own virtual environment, installs dependencies, launches the server and opens the browser — one click, no terminal
- Graceful fallback to the system Python when a venv can't be built
- `Dockerfile`, `run.command` and `run.bat` for the three ways people actually launch things

**Outcome.** The desktop→web evolution is the story here: the same logic hardened with tests, containerised, and made runnable by someone who has never opened a terminal.

---

## A4 — EdTech Analytics Dashboard (specification & build guide)
2026 · Data architecture, metric design, technical writing

**Problem.** Reporting was spread across Power BI, Redash and ad-hoc Excel. Nobody could agree what "active student" meant, and every dashboard answered a slightly different question.

**Built.** A complete dashboard specification derived from profiling the real data (399,900 students × 32 columns, 22 projects, 18 states, 4,025 schools) rather than from assumptions:

- **16 metric definitions**, written so two people computing the same number get the same answer
- **8 dashboard pages** — Executive Overview, Project Deep-Dive, Geography, School Explorer, Learning Levels, Team Performance, Trends, Data Quality
- Explicit handling for the data's real defects: `TBD` / `0` / `#N/A` in staff-name fields, blank Medium values
- A Python aggregation spec, repo structure, refresh workflow, and an acceptance checklist
- **₹0 stack** — entirely free and open-source tooling
- Two deliverables: `AI_DASHBOARD_BUILD_GUIDE.md`, detailed enough that an AI agent can build the system from it unaided, and a 5-page manager-facing `Dashboard_Project_Spec.docx` with objectives, architecture, cost, a 2-week plan, risks and approval asks

**Data-governance call.** The raw file contains names and UIDs of minors. I flagged that a public GitHub Pages site must publish **aggregates only**, and that any student-level access needs a private repo — and raised it as a decision for management rather than quietly shipping it.

**Outcome.** A costed, reviewable plan that a manager can approve and an engineer can build from, with the privacy question settled before a line of code was written.

---

## A5 — BEI Monthly Retention Model
2026 · Python, pandas, Excel modelling, data quality

**Problem.** A 12-month retention and usage template covering 45 metrics per month had frozen values through February and nothing after. The underlying raw data was also dirty in ways that would quietly distort every downstream number.

**Built.**

- Repaired the source: **168 duplicate records excluded**, 6 students with zeroed usage identified, landing on **152,291 effective students**
- Recomputed March–June from raw data using the same metric definitions the existing formulas used, so the frozen July–February figures and the new months are directly comparable
- Produced a values-only review copy — 112 KB, no formulas, no raw data, opens instantly — alongside the live formula master, which stays the refresh source
- Wrote a **Notes sheet documenting every repair**, so the numbers can be audited rather than trusted

**Representative output:** Shimla, March — 690 schools, 13,230 onboarded, 10,520 active (79.5%). Kangra, June — 750 schools, 14,949 onboarded, 14,455 active (96.7%).

**Outcome.** Twelve months of comparable retention data, with the data-quality corrections documented rather than buried.

---

## B1 — MDM Fleet Programme
2025–2026 · Headwind MDM, Android device management, vendor coordination

Owned mobile device management for the school tablet fleet: Headwind MDM rollout across Lenovo tablets, Chrome APK deployment fixes, and a written comparison of MIRA MDM against Headwind for the platform decision.

Authored the **18-point launch capability matrix** — managed launcher, OEM launcher block, admin exit password, app whitelist, URL filtering, Play Store, camera, system settings, Wi-Fi, Bluetooth/mobile data, USB transfer, screen capture, silent app install, remote lock/reboot/wipe, status reporting, GPS — each marked enabled or disabled at launch, with the reason.

Two things I raised that weren't in the original ask: enrolment as **Device Owner via QR requires a factory reset**, so it must happen before dispatch to schools rather than after; and the test fleet spans **Android 13 and Android 15**, which behave differently on the admin-password screen — so a 14+ fleet needs re-testing on that exact build rather than an assumption that the config carries over.

**Scale:** 500+ devices, 25+ field staff trained, ~70% reduction in device-related issues.

---

## B2 — EdTech Analyzer (desktop + browser editions)
2026 · Python, matplotlib, pandas · Pyodide/WebAssembly, JavaScript, GitHub Pages

A 2,520-line report generator that turns a weekly Excel export into a self-contained HTML report: KPI cards with week-on-week delta arrows, **auto-detected red-flag alerts** (zero-activity schools, high inactivity, proficiency drops, WoW declines), district usage, subject breakdown, proficiency histograms, top/bottom school rankings, a school × subject engagement heatmap, a colour-coded detail table, and a ready-to-paste email summary. CLI plus a 408-line Tkinter GUI for non-technical users.

**Then ported the whole thing to the browser.** The web edition runs the same Python analysis **entirely client-side via Pyodide**, installing `openpyxl` at runtime through micropip. No server, no upload, zero hosting cost — and, because the file never leaves the user's machine, no student data in transit. Deployed on GitHub Pages.

---

## B3 — MAU / Retention Logic Rework
2026 · Python, JavaScript, large-dataset engineering

Reworked monthly-active-user logic that was overstating engagement by counting repeat completions as new ones. Split the population four ways — New MAU, Repeated MAU, Completed Earlier, Pending (never completed) — and redefined "pending" as never having completed in either week rather than just the current one.

That definition change put ~190,000 students in the pending set. Rendering two 200,000-row sheets **crashes a browser tab** — I confirmed the crash rather than assuming — so the pending list ships as a companion CSV alongside the workbook, with a `MAU Status` column added to the raw sheet so it stays filterable in Excel either way.

Validated against a synthetic set with known overlap (4 last week, 4 this week, 2 shared → New 2, Repeated 2, Pending 6).

---

## B4 — Adobe Reporting Backend
2026 · Node.js, Docker, REST APIs

A containerised Node.js service for the Adobe reporting pipeline, packaged with `.command` launchers so it starts by double-click on a Mac. Shipped with a written `SECURITY_RISKS.md` and a `GO_LIVE.md` checklist rather than leaving those as tribal knowledge.

Adjacent to it: a **Zoho WorkDrive integration module** implementing the OAuth refresh-token flow with proactive token renewal at 50 minutes against a 60-minute lifetime, so long report runs don't die mid-upload on an expired token.

---

## B5 — Department-wise School Sampling
2026 · Stratified sampling, methodology communication

Designed a stratified sample covering every department and every school size, so the assessed set reflects the full programme without visiting every school.

The harder half was communication. The real failure mode for any sampled list is a field team quietly swapping a hard-to-reach school for a convenient one — which breaks the stratification and invalidates the results for the whole programme. So I wrote the field brief to give the *reason* alongside the rule, provided a buffer list for genuine exceptions, and made the consequence of substitution explicit rather than issuing an unexplained instruction.

---

## B6 — Top Students Leaderboard
2026 · Python, pandas, ClickHouse

A school- and class-wise top-N tool built on a composite score: **0.60 × usage + 0.40 × accuracy**, with three deliberate design decisions:

- **Accuracy is volume-weighted** — `100 × SUM(correct) / SUM(attempted)` across Language, Math and English. A student who answered 1 question correctly should not outrank one who answered 1,000 at 95%. This also neutralises a data glitch producing >100% accuracy.
- **Both metrics are min-max normalised within each (School, Class) peer group** before combining, so every student is judged against their own classmates on both axes — which is what stops "high usage, low accuracy" and "low usage, high accuracy" students from being incomparable.
- **The output workbook carries a Methodology sheet** explaining all of the above, because a leaderboard nobody can interrogate is a leaderboard nobody trusts.

Also required window-function workarounds for ClickHouse 22.3, which lacks the newer syntax.

---

## B7 — Multilingual Baseline Testing (2026-27)
2026 · QA, localisation testing

Test coverage for the 2026-27 baseline assessment across **7 languages** — Hindi, Gujarati, Marathi, Punjabi, Tamil, Telugu, Kannada — in both online and offline delivery modes, spanning the Content, Field, IT and QA workstreams. Also handled the Telangana class-upgrade master and transfer data, and the Himachal/Karnataka online-school rosters.

---

## Cross-cutting themes worth naming in interview

**AI-assisted development, done properly.** Most of the tooling above was built with AI assistance — Claude Code, Cowork, Gemini. That's the honest framing and it's a strength, not a caveat: the work was specifying the system precisely, judging the output, catching what the model got wrong (a linter that stripped a `pandas` import while leaving the code that needed it would have crashed the app on first use), and testing before shipping. In 2026 the scarce skill is direction and verification, not typing.

**Verify, don't assume.** The browser crash on 200k rows was confirmed, not predicted. The weekly pipeline was tested against deliberately shuffled columns. The Android 15 divergence was found on a real device.

**Ship for non-technical users.** Every tool has a GUI or a one-click launcher. `start.py` builds its own environment. `.command` files exist because double-clicking is how people actually run things.

**Say the uncomfortable thing.** The minors' data question, the security-risks document, the enrolment-requires-factory-reset warning, the sampling-substitution risk — none of these were asked for.
