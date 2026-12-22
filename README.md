# Vansh Anand

**Data science & applied AI · LLM reliability · Backend systems**

I build data and AI systems, then test whether their results hold up. My projects cover earnings-call analysis, satellite change detection, security for AI agents, and monitoring for LLM applications, from the data pipeline and model to the API and dashboard. I am an Integrated M.Tech student in Computer Science (Data Science) at VIT Vellore.

**🏆 Smart India Hackathon 2026:** our team project, [Prahari](https://github.com/Vansh-Anand/Prahari), was selected in its domain.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat) ![Power BI](https://img.shields.io/badge/Power_BI-B58900?style=flat)

## Selected work

### [Concall Truth Lab](https://public.tableau.com/app/profile/vansh.anand1837/viz/ConcallTruthLab/Dashboard1) — NLP on Indian earnings calls

Do company leaders dodge analyst questions, and do they keep their promises? This pipeline covers 75 calls from 20 Nifty 100 companies. The 50 answers the model ranks highest are 6.5 times as likely to be evasive as a random one, on companies it never saw. A simple count of hedge words does about as well, the labels are AI-written and not yet checked by a person, and the sample is too small to rank companies.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/concall-dark.svg">
  <img alt="Bar chart. Share of answers labelled evasive: random answer 5.6%, hedge-word count top 50 42%, my model top 50 36%." src="assets/concall-light.svg" width="100%">
</picture>

**Explore:** [live Tableau dashboard](https://public.tableau.com/app/profile/vansh.anand1837/viz/ConcallTruthLab/Dashboard1).

### [Prahari](https://github.com/Vansh-Anand/Prahari) — satellite detection of illegal mining

**Selected in its domain for Smart India Hackathon 2026.** Prahari uses free satellite and elevation data to estimate how much material a mine has dug out, and what royalty that could mean. In a team of six, I worked on satellite data ingestion and change detection. It has been run on two mines, and its results are meant to guide field checks, not replace them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prahari-dark.svg">
  <img alt="Four steps: collect satellite and elevation data, detect changed land, measure the volume dug out, estimate royalty. The first two are my part." src="assets/prahari-light.svg" width="100%">
</picture>

**Explore:** [overview and screenshots](https://github.com/Vansh-Anand/Prahari#readme) · [validation report](https://github.com/Vansh-Anand/Prahari/blob/main/docs/validation-report.md).

### [AgentSentinel](https://github.com/Vansh-Anand/AgentSentinel) — security for AI agents

A layered defence that checks what an LLM agent tries to do before it runs. In a test of 120 prompt injections per model, restricting the model's output with a grammar cut successful attacks from 61% to 0% on Qwen2.5-1.5B and from 34% to 0% on TinyLlama. It also wrongly blocked about half of TinyLlama's legitimate requests. Kernel monitoring is simulated, and hardware attestation is not implemented.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agentsentinel-dark.svg">
  <img alt="Bar chart. Successful prompt injections fell from 61% to 0% on Qwen2.5-1.5B and from 34% to 0% on TinyLlama." src="assets/agentsentinel-light.svg" width="100%">
</picture>

**Explore:** [architecture](https://github.com/Vansh-Anand/AgentSentinel/blob/main/docs/architecture.md) · [experiment and limitations](https://github.com/Vansh-Anand/AgentSentinel/blob/main/docs/experiments/exp1-cross-model-validation.md) · [what is claimed and what is not](https://github.com/Vansh-Anand/AgentSentinel/blob/main/reports/validation/research-claim-matrix.md).

### [DriftGuard AI](https://github.com/Vansh-Anand/DriftGuardAi) — monitoring for RAG applications

When a prompt, model, or retriever changes, did the answers change too? DriftGuard scores drift from three signals: contradiction detection, embedding similarity, and an LLM judge. It then suggests a likely cause. The cause classifier trains on synthetic examples until enough real cases are recorded.

**Explore:** [features and setup](https://github.com/Vansh-Anand/DriftGuardAi#readme) · [how drift is scored](https://github.com/Vansh-Anand/DriftGuardAi/blob/main/backend/app/services/drift_scoring_service.py).

### [Customer Support Automation](https://github.com/Vansh-Anand/AI-Powered-Customer-Support-Automation-System) — multi-agent workflow

A LangGraph workflow that sorts a customer query, sends it to one of four specialist agents, and retrieves answers from company documents. Refunds, cancellations, and account closures wait for a person to approve them. It runs on a local Llama model as a command-line demo.

**Explore:** [workflow and demo queries](https://github.com/Vansh-Anand/AI-Powered-Customer-Support-Automation-System#readme) · [graph definition](https://github.com/Vansh-Anand/AI-Powered-Customer-Support-Automation-System/blob/main/graph/workflow.py).

## Technical focus

| Area | Work represented in these projects |
| --- | --- |
| Data analysis | SQL, DuckDB and dbt models, event study, satellite imagery, Tableau and Power BI dashboards |
| Machine learning | Text classification, embeddings, anomaly detection, testing on unseen companies |
| LLM systems | Constrained decoding, drift scoring, retrieval, agent workflows with human approval |
| Software engineering | Python, FastAPI, PostgreSQL, React, automated tests |

For data roles, start with Concall Truth Lab. For AI engineering, start with AgentSentinel and DriftGuard AI.

**Contact:** [LinkedIn](https://www.linkedin.com/in/vansh-anand-175a43278/) · [Email](mailto:Vanshanand215@gmail.com)
