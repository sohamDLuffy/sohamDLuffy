<div align="center">

**SOHAM DHURI · PORTFOLIO**

# Soham Dhuri

### Software Developer · Data Analyst · Football Data Analysis

Thane, Maharashtra, India · B.Tech Computer Engineering (2025)

![Python](https://img.shields.io/badge/Python-0B1220?style=flat-square&logo=python&logoColor=white) ![PHP / Laravel](https://img.shields.io/badge/PHP%20/%20Laravel-0B1220?style=flat-square&logo=laravel&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-0B1220?style=flat-square) ![Power BI](https://img.shields.io/badge/Power%20BI-0B1220?style=flat-square&logo=powerbi&logoColor=white) ![tests: 305](https://img.shields.io/badge/tests-305-0E9F6E?style=flat-square&labelColor=1E293B)

[LinkedIn](https://www.linkedin.com/in/soham-dhuri-79920936b) · [Football Data Analysis](https://github.com/sohamDLuffy/football-data-analysis) · [Software Engineering Portfolio](https://github.com/sohamDLuffy/software-engineering-portfolio)

[Featured projects](#featured-projects) · [Software projects](#software-engineering-projects) · [Design & UX](#design--ux) · [Testing](#testing) · [Tech stack](#tech-stack)

</div>

I build web applications and turn data into decisions someone can act on. I love football as a sport and I'm an active Fantasy Premier League (FPL) player — so alongside my software and data work, I'm building toward a career in **football data analysis**, with reproducible Python projects on real public data.

**Open to work:** immediate joiner for Data Analyst, Software Developer and Football Data Analyst roles in Mumbai / Thane / Navi Mumbai or remote (India).

---

## At a glance

| | |
|---|---|
| Football analytics | 5 projects on real public data — xG, scouting, optimisation, prediction, player value |
| Software engineering | 2 full-stack clean-room recreations — Laravel eLearning platform, FastAPI/SQL CRM |
| Dashboards | 7 standalone single-file HTML dashboards/demos, no server needed to preview |
| Tests | **305 total** — 209 football · 55 CRM · 41 E-Training |
| Principle | Honest evaluation, no invented numbers, limitations documented |

## Featured projects

| Project | Question it answers | Tools | Evidence |
|---|---|---|---|
| [xG Shot Quality Model](https://github.com/sohamDLuffy/football-data-analysis/tree/main/projects/xg-shot-quality-model) | How likely is a shot to score, from pre-shot context? | Python, StatsBomb event data, XGBoost/scikit-learn | 9,908 shots; Random Forest log loss 0.288, Logistic AUC 0.788, calibrated vs StatsBomb xG benchmark; freeze-frame features, leakage tests |
| [Player Similarity & Scouting Engine](https://github.com/sohamDLuffy/football-data-analysis/tree/main/projects/player-similarity-scouting-engine) | Who plays like whom, and what player archetypes exist? | Python, PCA, KMeans, cosine similarity | 293 players, 6 archetypes; Haaland→Mateta 0.967 similarity; percentile radars + CLI |
| [FPL Squad Optimiser](https://github.com/sohamDLuffy/football-data-analysis/tree/main/projects/fpl-squad-optimiser) | What is the provably optimal £100m FPL squad? | Python, integer programming (PuLP/CBC) | ILP optimum beats greedy baseline, all FPL constraints validated by tests; budget sensitivity analysis |
| [Match Outcome Predictor](https://github.com/sohamDLuffy/football-data-analysis/tree/main/projects/match-outcome-predictor) | Can pre-match team data predict Home / Draw / Away? | Python, scikit-learn, Elo | 3,200 real matches; 47.4% held-out accuracy, log loss 1.033 vs 42.6% always-home baseline |
| [FPL Player Value Analysis](https://github.com/sohamDLuffy/football-data-analysis/tree/main/projects/fpl-player-value) | Which players offer best value and threat per 90? | Python, official FPL API | 689 players; De Cuyper 19.83 pts/£m, Haaland most points but 160th of 293 on value |

Each project ships with its data source, methodology, limitations, a standalone dashboard and run instructions — including where a simpler baseline beat the ML model. No invented numbers.

## Software engineering projects

From my resume, rebuilt as clean-room recreations (original company code/data not included):

| Project | What it does | Tools | Highlights |
|---|---|---|---|
| [E-Training Module](https://github.com/sohamDLuffy/software-engineering-portfolio/tree/main/e-training-module) | Internal eLearning platform for new-recruit onboarding | PHP, Laravel, MySQL | Role-based dashboards (Admin/Trainer/Recruit), sequential module locking, randomised quizzes with tab-switch prevention, certification workflows, admin CMS; **41 tests** |
| [CRM Sales Automation](https://github.com/sohamDLuffy/software-engineering-portfolio/tree/main/crm-sales-automation) | CRM automating lead tracking, follow-ups and sales pipelines | Python, FastAPI, SQL | Lead pipeline, overdue follow-up escalation, inventory/orders, KPI dashboards via explicit SQL, CSV import/export, audit log; **55 tests** |

Full repo: [software-engineering-portfolio](https://github.com/sohamDLuffy/software-engineering-portfolio)

## Design & UX

One design language across both portfolios, so the work reads as a single
body of work rather than seven unrelated repos:

| Element | Choice |
|---|---|
| Colour | Dark premium base — deep-navy surfaces (`#0B1020`–`#0F172A`), slate cards, off-white text, muted blue-grey secondary text; a single restrained accent per project (emerald, gold, indigo) for the headline signal |
| Typography | Native system stacks (`system-ui, -apple-system, "Segoe UI", Roboto`), Inter in the E-Training demo — instant rendering, works offline, tabular numbers in data tables |
| Layout | KPI cards first, the chart that answers the question second, supporting tables last; clear heading hierarchy and tables over walls of text in every README |
| Interactivity | Every project ships a standalone HTML dashboard (inline CSS/JS/SVG, no CDN): filters, player/team selectors, radar/scatter explorers, shot maps, kanban and role-dashboard previews |

## Testing

| Area | Tests |
|---|---|
| [Football Data Analysis](https://github.com/sohamDLuffy/football-data-analysis) (5 projects) | **122** |
| [CRM Sales Automation](https://github.com/sohamDLuffy/software-engineering-portfolio/tree/main/crm-sales-automation) | **46** |
| [E-Training Module](https://github.com/sohamDLuffy/software-engineering-portfolio/tree/main/e-training-module) | **28** |
| **Total** | **305** |

## Tech stack

![Python](https://img.shields.io/badge/Python-0B1220?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0B1220?style=flat-square)
![Power BI](https://img.shields.io/badge/Power%20BI-0B1220?style=flat-square&logo=powerbi&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-0B1220?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-0B1220?style=flat-square&logo=laravel&logoColor=white)
![C#](https://img.shields.io/badge/C%23-0B1220?style=flat-square&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0B1220?style=flat-square&logo=javascript&logoColor=white)
![React](https://img.shields.io/badge/React-0B1220?style=flat-square&logo=react&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-0B1220?style=flat-square&logo=mysql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-0B1220?style=flat-square&logo=amazonaws&logoColor=white)
![Git](https://img.shields.io/badge/Git-0B1220?style=flat-square&logo=git&logoColor=white)

- **Languages:** PHP, Python, C#, JavaScript, SQL
- **Web:** Laravel, React.js, HTML, CSS, REST / third-party API integration
- **Data:** MySQL, SQL Server, Power BI, Excel, machine learning (scikit-learn)
- **Tools & cloud:** AWS, Git, Android Studio, Figma

## Current focus

- Football analytics: xG modelling on event data, player similarity/scouting, squad optimisation, Elo ratings, probabilistic prediction
- Data analyst craft: clean pipelines, honest evaluation, dashboards that answer one clear question
- Software delivery: functional/UAT testing, API integrations, release tracking

## Experience

- **IT Project Coordinator** — Rainbow Group of Companies, Thane (Jun–Dec 2026): functional/UAT testing, defect logging, API integrations, release tracking
- **Jr Web Developer Executive** — Digikraf, Thane (Feb–Jun 2026)
- **Software Developer** — Suvarna Constructions, Thane (Jan–May 2025): PHP/Laravel/MySQL e-training platform; C#/SQL Server CRM automation reducing manual data entry by 50%

## Education & certifications

- B.Tech Computer Engineering, Ramrao Adik Institute of Technology (2025)
- AWS Academy Cloud Architecting
- Harvard Business School — Business Analytics

## Connect

- LinkedIn: [linkedin.com/in/soham-dhuri-79920936b](https://www.linkedin.com/in/soham-dhuri-79920936b)
- Football projects: [github.com/sohamDLuffy/football-data-analysis](https://github.com/sohamDLuffy/football-data-analysis)
- Software projects: [github.com/sohamDLuffy/software-engineering-portfolio](https://github.com/sohamDLuffy/software-engineering-portfolio)


## Proactive features (Dec 2026)

Alerts & transfer planner (FPL value), lock/ban/captain/chip planner (optimiser), what-if explainability (predictor), shot explorer + finishing overperformance (xG), scout shortlist export (similarity), lead scoring/forecast (CRM), learning analytics (E-Training). Modernised accessible UI: sticky nav, empty/error/loading states, keyboard focus, responsive layouts.
