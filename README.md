# Vansh Anand

**Data science & applied AI · LLM reliability · Backend systems**

I build data, AI and backend systems, then test whether they hold up. I am an Integrated M.Tech student in Computer Science (Data Science) at VIT Vellore, looking for data science, data analyst and backend internships.

**[LinkedIn](https://www.linkedin.com/in/vansh-anand-175a43278/) · [Email](mailto:Vanshanand215@gmail.com) · [Live project: Concall Truth Lab](https://concall-truth-lab.vercel.app)**

## Highlights

- 📜 **Patent application published in India (December 2026):** [FieldGuard](#fieldguard--catching-wrong-values-in-ai-extracted-data), application no. 202641151166. I am one of five inventors.
- 🏆 **Smart India Hackathon 2026:** our team project, [Prahari](#prahari--satellite-detection-of-illegal-mining), was selected in its domain.
- 📊 **Live analytics site:** [Concall Truth Lab](https://concall-truth-lab.vercel.app), 1,672 answers from 75 Indian earnings calls.
- 🎟️ **Tested under failure:** [SurgeQueue](#surgequeue--backend-for-a-high-demand-ticket-sale) sold no seat twice, even when the database was killed in the middle of a sale.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat) ![Power BI](https://img.shields.io/badge/Power_BI-B58900?style=flat)

## Selected work

### FieldGuard — catching wrong values in AI-extracted data

**Patent application published · India · No. 202641151166**

When an AI model turns a document into structured data, the format can be perfect while a value is wrong. FieldGuard reads each document in two ways, compares the answers, and checks again only the fields that disagree. Across 12 test sets it used 54% fewer model calls than checking every field. Its standard rule fixed 153 wrong values and broke 56 correct ones; a stricter rule broke only 4, but fixed fewer.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fieldguard-dark.svg">
  <img alt="Bar chart. Model calls compared with checking every field again (100%): FieldGuard used 55% on contracts and 39% on receipts, with the same or better accuracy." src="assets/fieldguard-light.svg" width="100%">
</picture>

| Patent record | |
| --- | --- |
| Title | System and Method for Selective Field-Level Verification of Language-Model Document Extraction |
| Application no. | 202641151166 (India) |
| Filed / published | 15 December 2026 / 18 December 2026 |
| Status | Published, not yet granted |
| Inventors | Five, from VIT Vellore |

### SurgeQueue — backend for a high-demand ticket sale

Thousands of people want a few seats at the same moment, and no seat may be sold twice. SurgeQueue covers the whole sale: a fair waiting room, five-minute seat holds, payments, refunds and tickets. It runs three copies of the app behind Nginx, with PostgreSQL, Redis and seven background workers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/surgequeue-dark.svg">
  <img alt="Bar chart of booking requests per second with 500 buyers and 100 seats. Check then update: 303, and it sold seats twice. Optimistic lock 100, row lock waiting 304, row lock skip locked 460, atomic SQL update 486, Redis script 2,063: none sold a seat twice." src="assets/surgequeue-light.svg" width="100%">
</picture>

| Test on one laptop | Result |
| --- | --- |
| 5,000 buyers, from queue to ticket | 3,893 paid, 3,893 tickets, 0 seats sold twice |
| App copy, Redis and PostgreSQL killed during a sale | 380 paid, 380 tickets, 0 seats sold twice |
| Payment company stops answering | Buyers are moved to a second one automatically |

Payments run in test mode. The repository is private for now; I am happy to walk through it.

### [Concall Truth Lab](https://concall-truth-lab.vercel.app) — do Indian companies answer the question?

I turned 75 earnings calls from 20 Nifty 100 companies into 1,672 labelled answers, a tested SQL model and three dashboards. Questions that ask for one thing got a full answer 63% of the time, against 46% for three or more. Counting hedging words found dodges about as well as my trained model, so I recommend the simpler method. The labels come from AI: a second AI model agreed on 70% of them, and one outside person matched 22 of 30.

<a href="https://concall-truth-lab.vercel.app"><img alt="Concall Truth Lab dashboard: 1,672 answers, 57% answered in full, 37% in part, 6% not answered, with charts by quarter and by number of things asked." src="assets/concall-dashboard.jpg" width="100%"></a>

**Explore:** [live site](https://concall-truth-lab.vercel.app) · [Tableau dashboard](https://public.tableau.com/app/profile/vansh.anand1837/viz/ConcallTruthLab/Dashboard1).

### [Prahari](https://github.com/Vansh-Anand/Prahari) — satellite detection of illegal mining

**Selected in its domain for Smart India Hackathon 2026.** Prahari uses free satellite and elevation data to estimate how much material a mine has dug out, and what royalty that could mean. In a team of six, I worked on satellite data ingestion and change detection. It has been run on two mines, and its results are meant to guide field checks, not replace them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prahari-dark.svg">
  <img alt="Four steps: collect satellite and elevation data, detect changed land, measure the volume dug out, estimate royalty. The first two are my part." src="assets/prahari-light.svg" width="100%">
</picture>

**Explore:** [overview and screenshots](https://github.com/Vansh-Anand/Prahari#readme) · [validation report](https://github.com/Vansh-Anand/Prahari/blob/main/docs/validation-report.md).

### [AgentSentinel](https://github.com/Vansh-Anand/AgentSentinel) — security for AI agents

A layered defence that checks what an AI agent tries to do before it runs. Restricting the model's output with a grammar stopped all 120 test attacks on each of two small models. It also wrongly blocked about half of the legitimate requests on one of them. Kernel monitoring is simulated, and hardware attestation is not implemented.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agentsentinel-dark.svg">
  <img alt="Bar chart. Successful prompt injections fell from 61% to 0% on Qwen2.5-1.5B and from 34% to 0% on TinyLlama." src="assets/agentsentinel-light.svg" width="100%">
</picture>

**Explore:** [architecture](https://github.com/Vansh-Anand/AgentSentinel/blob/main/docs/architecture.md) · [experiment and limitations](https://github.com/Vansh-Anand/AgentSentinel/blob/main/docs/experiments/exp1-cross-model-validation.md).

### More projects

- **[DriftGuard AI](https://github.com/Vansh-Anand/DriftGuardAi):** detects when an AI application's answers change after a prompt, model or data update.
- **[Customer Support Automation](https://github.com/Vansh-Anand/AI-Powered-Customer-Support-Automation-System):** a LangGraph workflow with four specialist agents and human approval for refunds.

## Where to start

| Hiring for | Look at |
| --- | --- |
| Data analyst | Concall Truth Lab: SQL, dbt, Tableau, Power BI, findings with their limits |
| Data science and AI | FieldGuard, AgentSentinel, DriftGuard AI |
| Backend | SurgeQueue: concurrency, queues, payments, failure testing |
