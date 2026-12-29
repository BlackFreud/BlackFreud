# Jan Froyd R. Item, CE

**Civil engineering software, offline-first web & Android apps, and construction/operations workflow automation**

I build civil engineering tools, offline-first web and Android applications, and workflow automation for repetitive engineering, laboratory, and construction operations. I am a PRC-licensed civil engineer and Laboratory Custodian for the Surveying Laboratory at the University of Mindanao.

Across public and private projects, my work spans surveying and structural calculators, laboratory inventory and attendance systems backed by PostgreSQL/Supabase and Python, Google Workspace and Apps Script automation, PlanSwift Metric 10.3 quantity takeoffs, and Kotlin/Jetpack Compose mobile apps designed to work without constant connectivity. Institutional, client, and in-development repositories remain private.

**Tagum City, Philippines (UTC+8) | Open to remote part-time roles (10–20 hrs/week)**

[Portfolio](https://janfroyd.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/jan-froyd-i-9b304a3b4) · [Upwork](https://www.upwork.com/freelancers/~010a84101cb9eb7793)

## Selected public work

| Project | Implementation and evidence scope |
| --- | --- |
| [Surveying Laboratory DTM Simulator](https://github.com/BlackFreud/Surveying-Laboratory) | Python/Streamlit/Plotly interactive Digital Terrain Model exhibit: Delaunay TIN surface, contour interpolation, Philippine BSWM slope bands, and DPWH reference cut/fill simulation. Includes 7 pytest modules; educational exhibit, not a certified survey design tool. |
| [MEPCE Structural Design Suite](https://github.com/BlackFreud/MEPCE-Structural-Design) | Zero-dependency browser calculator ([live demo](https://blackfreud.github.io/MEPCE-Structural-Design/)) for beam, column, slab, and footing checks under NSCP 2015 / ACI 318-14 with SI/English unit toggle and print computation sheets. Known code limits are documented in the README; rapid verification aid, not an engineer-of-record sign-off. |
| [Physics Engine for Civil Engineers](https://github.com/BlackFreud/physics-engine-web) | Decoupled React/Vite (Recharts, KaTeX) frontend and Python/FastAPI backend covering unit conversions, vectors, kinematics, projectile motion, and dynamics. Runs locally; hosted deployment and automated test suite are not yet set up. |

## Workflow, takeoff, and engineering case studies

- [PlanSwift Metric 10.3 Quantity Takeoffs](https://janfroyd.pages.dev/work/planswift-takeoff): 19-item 2-storey residential electrical takeoff (15 Count items totaling 73.0 EA + 4 Linear runs totaling 167.9 m) plus 8 room area takeoffs with color-coded plan markups and BOQ summary; portfolio samples built on tutorial drawings.
- [CE-LERMS — Equipment borrowing automation](https://janfroyd.pages.dev/work/ce-lerms): phone-to-PDF workflow using Google Sheets, Apps Script, Drive, and Gmail. Piloted in the Surveying Laboratory (28 borrow transactions, 28 slip PDFs, 181 item lines, 97 automated `node:test` tests); institutional source is private.
- [Forms Batch Maker — Offline forms and faculty workbench](https://janfroyd.pages.dev/work/forms-batch-maker): browser-based tools generating 18 official lab forms (with 3-role RBAC and encrypted reference manuals) plus an 8-module faculty workbench (50-seat plans, Sheets-synced KPI tracking, grade forecasts across 56 BSCE course syllabi / 55 grading policies, Student View, and exam TOS exports), with 14 automated test suites passing; source is private.
- [PresenCE — Governed event attendance rollout](https://janfroyd.pages.dev/work/presence): offline-first Android/Supabase attendance system with Ed25519-signed QR IDs, scaled to **v2.7.0** (21 git tags). Includes a finalized 225-student online seminar (0 manual entries), Nov 2026 live pilot (77 of 127 students recorded, 0 double counts, two-person Finalize), 543 dashboard Vitest tests + 56 pgTAP DB tests, ASD-STE100 turnover docs, and a synthetic 50,000-student load test; source is private.
- **Surveying Studio** *(private)*: unified contour-map and road-alignment workbench in TypeScript (7-layer architecture, 76 Vitest tests across 14 files, 14-section A4 reports, DPWH DGCS / AASHTO catalog), with an earlier standalone [Contour Map live demo](https://contour-map.blackfreud.workers.dev).
- **CELAMS** *(private)*: `v0.9.0` pre-release (formerly SLAEMS) Python/FastAPI + SQLAlchemy/Alembic multi-laboratory asset and hierarchical location governance system; Surveying pilot not yet activated.
- **UM CEE Courseware & Second Brain** *(private)*: verified LaTeX and OMML courseware across 56 BSCE courses paired with an Obsidian vault synced via `coursectl`.
- **SeatSync** *(private)*: `v1.2.2` offline-first Android attendance app on a digital seat plan (Kotlin, Jetpack Compose, Room schema 11, AES-256-GCM `.ssbk` backups, up to 50 students/class, internet permission removed).
- **CE Lab Admin System** *(private)*: 5-module free-tier Google Workspace lab operations system covering Cabinet Control, Repair/Calibration (with Calendar + Form), Requisition Matrix (1-click receive + PDF), Equipment Development Plan, and Facility Maintenance + Job Orders (with 5 `node:test` suites).
- **TAYOVRA** *(in-development prototype, private)*: Philippine-first construction operations platform for small contractors (pre-v0.1.0 local synthetic prototype covering WBS/field progress, Foreman → PM → Owner workflow, and planned RFI/Submittal/Punch tracking).

## Background

Previously, I worked as a Project Engineer for Construction Support & Renovation at Philippine Seven Corp. (45+ renovation and warranty concerns tracked to close), taught AutoCAD, building design, and structural mechanics to 300+ students at St. Mary's College of Tagum, completed a QA/QC internship at Frey–Fil Corporation, and worked 15 months remotely as an accuracy-graded 2D/3D LiDAR Annotator at Remotasks.

BS Civil Engineering, University of Mindanao (PRC-licensed Civil Engineer, COSH & BOSH Safety Officer 2). M.Eng. in Civil Engineering currently in progress.

**Core tools:** Python (FastAPI, Streamlit, SciPy), TypeScript/JavaScript (React, Vite, Cloudflare Workers), Kotlin (Android, Jetpack Compose, Room), PostgreSQL/Supabase, Google Sheets & Apps Script, LaTeX, Obsidian, PlanSwift Pro Metric 10.3, AutoCAD, Revit, ETABS, STAAD Pro.

I use AI coding assistants with human engineering review and verification during development.
