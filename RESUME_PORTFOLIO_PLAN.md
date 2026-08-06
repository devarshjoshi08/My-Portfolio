# Résumé + Portfolio — Working Plan

**Owner:** Devarsh Ashwinbhai Joshi
**Prepared:** 6 August 2026
**Status:** DRAFT — awaiting your annotations
**Baseline CV:** `Devarsh Joshi - CV.pdf` (6 pages, ends with "Portfolio & Projects: Available upon request")

---

## How to use this file

Everywhere you see a checkbox, mark it. Add free-text notes on the line below any item — I'll read your edits and act on them.

- `[x]` = include it
- `[ ]` = leave it out (default if you don't tick)
- `[?]` = you're unsure, ask me
- Anything you type under an item is treated as an instruction

You do not need to gather anything. Everything below was pulled off your machine already, except the three items flagged in **§2 Access gaps**.

---

## 1. What I actually found on your machine

### 1a. Cowork task history — 24 sessions, all recovered

I read these directly from the local session store; no re-running of prompts needed.

| # | Session | Looks like |
|---|---|---|
| 1 | MIRA dashboard review and testing | QA audit — 34 tickets, 36 test cases, 7 annotated screenshots |
| 2 | EdTech analyzer web version | Browser-based Excel analyser (Pyodide/micropip, GitHub Pages) |
| 3 | Web version of automailer | Flask app, 34-test suite, one-click launcher |
| 4 | automailer_prod.py Mac setup | Packaging/deployment of the AutoMailer |
| 5 | Redash data download GUI script | Redash + ClickHouse weekly pipeline, GUI |
| 6 | Redash downloader app setup | Same tool, install/setup pass |
| 7 | Weekly data automation script | Node.js CLI generator for the weekly report |
| 8 | Weekly report tool execution plan | Design/spec for the above |
| 9 | Weekly automation model plan | Architecture pass |
| 10 | Automated data extraction system | Extraction pipeline |
| 11 | Data extraction and email automation plan | Extraction → mail design |
| 12 | PowerBI weekly data dashboard | 8-page dashboard spec + manager-facing .docx |
| 13 | AI dashboard build guide | Machine-readable build spec for the dashboard |
| 14 | GitHub repo connection | MAU logic rework, pending-student CSV, repo publish |
| 15 | BEI monthly retention template expansion | 12-month × 45-metric retention model, data repair |
| 16 | School and class-wise top students script | Leaderboard tool + encoding fix |
| 17 | Department-wise school sampling | Sampling methodology + field communication |
| 18 | Lenovo K9 password entry UI issue | MDM policy matrix, Android 13/15 device testing |
| 19 | List formatter with custom delimiters | Small utility |
| 20 | Folder review and logic suggestions | Code/logic review |
| 21 | Grammar verification for articles | Writing/editing |
| 22 | News letters | Newsletter authoring |
| 23 | Girlfriend increment celebration website | Personal — excluded by default |
| 24 | Customize Claude to your role | Setup — not portfolio material |

### 1b. Claude Code session logs — 3 repos found

Located at `~/.claude/projects/`:

- `-Users-devarsh-joshi-clanalysis` → repo at `~/clanalysis`
- `-Users-devarsh-joshi-Desktop-Adobe` → repo at `~/Desktop/Adobe`
- `-Users-devarsh-joshi-redash-report` → repo at `~/redash-report`

I can see these files exist but **cannot open them yet** — see §2.

### 1c. Project folders on disk

| Path | Contents |
|---|---|
| `~/Desktop/Adobe` | `automailer_prod.py`, `excel_automation_tool_ULTRA_ROBUST_1.py`, `zoho_workdrive_module.py`, `student_usage_analysis.py`, `zoho_integration_guide.md` |
| `~/Desktop/pythonautomation_Mailer` | AutoMailer run artefacts — ~100 per-person report folders (LIC / Lead / Manager roles), email send logs |
| `~/Desktop/Weekly_Insights_AI` | 10+ dated `EdTech_Summary_*.xlsx` outputs, Apr–Jun 2026 |
| `~/Desktop/Weekly Data` | `All projects_Data_2025-07-01 to 2026-06-14.xlsx` |
| `~/Desktop/Baseline 2026-27` | Multilingual demo/QA files — Hindi, Gujarati, Marathi, Punjabi, Tamil, Telugu, Kannada; online + offline |
| `~/Desktop/Redash_Weekly` | Dashboard build guide + project spec |
| `~/Desktop/Coworks/WeeklyAutomation/weekly-report-tool` | Node.js weekly report generator |
| `~/Claude/Projects/Adobe Clay/adobe-backend` | Node.js + Docker service, `.command` launchers, `SECURITY_RISKS.md`, `GO_LIVE.md` |
| `~/Claude/Projects/Adobe Clay/clanalysis-update` | Front-end + patches for the analysis tool |
| `~/Claude/Projects/My Portfolio` | **Empty** — this is where the site will be built |

---

## 2. Access gaps — three things I need unblocked

I can *list* files anywhere but can only *read* inside folders you've connected to this session. Right now only `My Portfolio` is connected.

- [ ] **G1.** Connect `~/Desktop/Adobe` — lets me read your actual Python source and describe the tools accurately instead of from memory
- [ ] **G2.** Connect `~/clanalysis` and `~/redash-report` — lets me read `git log` and write dated, commit-backed bullets
- [ ] **G3.** Confirm whether the Claude Code session logs under `~/.claude/projects/` are worth mining, or whether git history alone is enough

- My Comment : also use automailer and redash automation folder from the desktop 
If you'd rather not connect anything, say so — I'll build everything from §1a and §1c, which is already substantial. The cost is that project bullets will be less precise on dates and tech detail.

---

## 3. Project shortlist — mark what goes in

Tick to include. My recommendation is in the last column. Anything unticked is dropped from both résumé and site.

### Tier A — strongest, recommend all

- [ ] **A1. Weekly Insights Automation Suite** — Redash + ClickHouse → Excel pipeline. Two-query download, 383k-row `userDetails` merge, name-based column matching, auto-dated windows, backup/rollback, GUI. Replaced a manual Monday routine.
  - *Rec: include, lead project*
- [ ] **A2. AutoMailer** — role-based report generation (LIC / Lead / Manager) + 1,000+ personalised emails in one run. Now exists in three forms: desktop Python, packaged Mac build, and a Flask web app with a 34-test suite.
  - *Rec: include — the desktop→web evolution is the story*
- [X] **A3. MIRA Dashboard QA Audit** — 34 tickets (24 bugs, 10 improvements), 36 test cases, 7 annotated screenshots, JIRA-import-ready xlsx. Caught an RBAC leak exposing 85,870 students across 207 schools, plus impossible metrics (42.6 hrs/day device usage) and cross-dashboard inconsistencies.
  - *Rec: include — this is your QA/analytical-rigour proof*
- [ ] **A4. EdTech Analytics Dashboard (spec + build guide)** — 8-page dashboard designed off real data (399,900 students × 32 columns, 22 projects, 18 states, 4,025 schools). 16 metric definitions, data-quality handling, ₹0 cost stack, 2-week plan, manager-facing spec doc.
  - *Rec: include*
- [?] **A5. BEI Monthly Retention Model** — 12 months × 45 metrics. Repaired the source data (168 duplicates excluded, 6 zeroed students, 152,291 effective students), rebuilt Mar–Jun from raw, documented every repair.
  - *Rec: include*

### Tier B — good, include if space allows

- [ ] **B1. MDM Fleet Programme** — Headwind rollout on Lenovo tablets, 18-point capability matrix, Device Owner/QR enrolment, Android 13 vs 15 behaviour testing, Chrome APK deployment fixes
- [ ] **B2. EdTech Analyzer (browser edition)** — Excel analysis running entirely client-side via Pyodide, deployed on GitHub Pages, zero server cost
- [ ] **B3. MAU / Retention Logic Rework** — new vs repeated vs pending MAU across ~190k students, browser memory limits worked around with a companion CSV
- [ ] **B4. Adobe Reporting Backend** — Node.js + Docker service with `.command` launchers, documented security risks and go-live checklist
- [ ] **B5. Department-wise School Sampling** — stratified sampling design plus the plain-language field brief that made teams stick to the list
- [ ] **B6. Top Students Leaderboard** — school/class-wise ranking tool, ClickHouse 22.3 window-function workarounds
- [ ] **B7. Multilingual Baseline Testing (2026-27)** — QA across 7 languages, online + offline modes

### Tier C — mentioned in your brief, needs your confirmation

These came from the earlier chat summary. I found no supporting files, so confirm before I write them up.

- [X] **C1. `launchd` nightly cleanup job** — built without admin rights
- [X] **C2. Mindspark Control Panel (MCP) ownership** — Shiksha task TAT cut from 7 days to 24–48 hrs
- [X] **C3. P&G Shiksha hardware repair** — budget and approvals across 41 schools
- [X] **C4. Global Logic "Digi Vidya Shala"** — 3 partner schools, partner coordination
- [X] **C5. Redash Integration Utility + MIRA NL query module** — Gemini + Claude, PostgreSQL module

### Excluded by default

- [X] Girlfriend increment celebration website *(tick only if you want it in a "fun builds" section)*
- [X] List formatter, grammar checks, newsletters, Cowork setup

---

## 4. What's missing from your current CV

Your CV under-sells you in five specific ways. Tick what you want fixed.

### 4a. Numbers that are now provably bigger

- [ ] "300K+ records" → **399,900 students × 32 columns**; separately a **383,000-row** `userDetails` join
- [ ] "8 Indian states" → evidence shows **18 states, 22 projects, 4,025 schools**
  - *Flag: confirm which is your actual scope vs. the org's total. Don't inflate.*
- [ ] "500+ schools" → same question as above
- [ ] Add **152,291 effective students** (BEI retention model) and **~190,000** (MAU pending analysis) as separate project-level figures
- [ ] Add **1,000+ emails per run** for AutoMailer (already in CV, but bury it less)

### 4b. Skills you demonstrably have that the CV never mentions

- [ ] **Web development** — Flask, HTML/CSS/JavaScript, Node.js, GitHub Pages deployment- My Comment - AI Assisted , also most things i have done in claude is AI assisted so take this note and make accroding
- [ ] **Pyodide / WebAssembly** — running Python analysis fully client-side in a browser
- [ ] **Docker** — containerised the Adobe backend
- [ ] **Testing** — wrote and maintained a 34-test suite; systematic test-case authoring (36 cases for MIRA)
- [ ] **REST API integration** — Redash API, Zoho WorkDrive, Adobe
- [ ] **Git / GitHub** — repos, patches, Pages deployment
- [ ] **AI-assisted development** — Claude Code, Cowork, Gemini; prompt/spec authoring for AI-built systems *(strong 2026 differentiator — recommend prominent placement)*
- [ ] **QA & bug triage** — reproduction, severity ranking, JIRA-ready documentation
- [ ] **Data governance / PII awareness** — you flagged that publishing minors' student-level data to a public site was unacceptable and split public aggregates from a private raw path

### 4c. Sections to add

- [ ] **Portfolio & GitHub links** at the top, next to email — this is the whole point of the exercise
- [ ] **Selected Projects** section with one line + link each, replacing the long "Key Achievements" prose
- [ ] **Tools I've built** — a short table: tool, users, what it replaced, time saved

### 4d. Things to cut or change

- [ ] **Trim 6 pages → 2** (3 if you insist). Recruiters don't read page 4.
- [ ] **Remove Date of Birth** — not standard on modern CVs, and it invites age bias
- [ ] **Remove "Current CTC: Negotiable"** — it's a negotiation line, not a CV line
- [ ] **Fix "MCA | 2022 – Present"** — four years reads as stalled. Add an expected completion date, or mark it as in progress with a target term.
- [ ] **De-duplicate** — the 80% automation / 15+ hours / 12%→2% figures appear in three separate sections. Once each.
- [ ] **Soften unverifiable percentages** — "improved decision-making efficiency by 40%" and "improved system adoption by 25%" will be challenged in interview. Keep only the ones you can defend with a source.
  - *Tell me which of these you can back up and I'll keep exactly those.*
- [ ] **Add a second email** — CV uses `devarshjoshi2001@gmail.com`; you're also at `devarsh.joshi@ei.study`. Keep personal only for job search.

### 4e. Positioning question

Your CV title is *"Data Analyst | Business Intelligence Specialist | Automation Expert."* The evidence now supports a sixth-gear version: someone who **ships internal tools end to end** — spec, build, test, deploy, support — not just analyses data.

- [ ] Keep current positioning
- [ ] Reposition as **"Data & Automation Engineer"** / **"Analytics Engineer"**
- [ ] Two-version approach: analyst CV + tooling/engineering CV, same portfolio
  - *Rec: two versions. Costs me little, doubles your reach.*

---

## 5. Portfolio site — proposed build

- [ ] **Approve overall approach** (edit anything below)

**Stack:** single-page static HTML + CSS, no framework, no build step. Loads instantly, works offline, GitHub Pages–ready, nothing to maintain.

**Structure:**

1. Hero — name, one-line positioning, links (email, LinkedIn, GitHub, CV download)
2. Impact strip — 4–5 headline numbers
3. Projects — one card per Tier A/B item you ticked: problem → what I built → stack → outcome
4. Skills — grouped, honest
5. Experience — condensed timeline
6. Contact

**Decisions I need from you:**

- [ ] **Screenshots?** Every visual you have contains real student data. Options: (a) no images, text-only cards; (b) I generate synthetic-data mockups; (c) you supply redacted screenshots.
  - *Rec: (b)*
- [ ] **Code links?** Some repos contain org data and credentials (`.env` files present in `adobe-backend`). Options: (a) no code links; (b) I build sanitised public demo repos with synthetic data; (c) private repos, link on request.
  - *Rec: (b) for AutoMailer and the browser analyser; (a) for everything else*
- [ ] **Employer naming?** Name Educational Initiatives throughout, or say "a national EdTech organisation" for the sensitive projects?
- [ ] **Domain?** `devarshjoshi.github.io` (free) or a custom domain you buy
- [ ] **Deploy?** I push it via the GitHub connector, or I hand you the files

---

## 6. Execution plan — what I'll do, in order

Nothing starts until you've marked up §3–§5.

**Phase 0 — you annotate this file.** Tick boxes, add notes. Tell me when done.

**Phase 1 — fill gaps (≈15 min).** Connect any folders from §2. I read the source and git history for the projects you ticked, and confirm the Tier C items.

**Phase 2 — write the master project dossier.** One `PROJECTS.md` holding the full write-up of every approved project: problem, approach, stack, scale, outcome, my specific role. This is the single source of truth that both the CV and site draw from — write once, reuse twice.

**Phase 3 — rebuild the CV.** Produce `Devarsh_Joshi_Resume.docx` (2 pages) plus a PDF, with the §4 fixes applied and a live portfolio URL replacing "available upon request." If you chose the two-version route, a second `..._Engineering.docx`.

**Phase 4 — build the site.** `index.html` + `styles.css` in this folder. You open it locally and review before anything is published.

**Phase 5 — sanitised demo repos** (only if you picked option (b) in §5).

**Phase 6 — publish.** Push to GitHub Pages, confirm the live URL, then patch that exact URL into the CV. Deliver both files.

**Phase 7 — verify.** Cross-check every number on the CV against the dossier; confirm no real student data, credentials, or `.env` contents made it into any published file; test every link; run the site past a spell/grammar pass.

---

## 7. Open questions

Answer inline — one line each is fine.

1. **Target roles?** Data analyst, analytics engineer, BI developer, or all three? Changes what gets emphasised. My comment : so in last July I got promotion  and became Lead - Project management as well. so operation monitoring is also a part.
2. **Target geography?** Ahmedabad / anywhere in India / remote-international? Changes CV format conventions. Yes Ahmedabad on site only
3. **Timeline?** Applying this week, or building an asset for later? Both
4. **Is your employer aware?** Determines how openly I can name EI and describe internal systems. Yes it's open
5. **Which of the soft percentages in §4d can you defend** if an interviewer pushes back? Did not get the question , you can consider best for me
6. **Anything from 2022–2024 worth adding?** The logs only cover recent work; your first two years are thin in evidence. so regarding the MCA , i  am doing it externarly , since I am doing job with it as well, not focused right now in it. hence 1 subject is yet to clear .

---

*Mark this file up and send it back. I'll work only from what you've ticked.*
