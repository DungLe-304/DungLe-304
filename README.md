<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" alt="Tony Le, Data Science @ Truman State University" width="100%">
  </picture>
</p>

I'm a Data Science student with a Math minor at Truman State University (GPA **3.79**). I want to use statistics and machine learning on health data, and I'm looking for a **Summer 2027 research position**. I'm also open to data analyst, data science and data engineering internships.

<p align="center">
  <a href="https://www.linkedin.com/in/dung-le430/"><img src="https://img.shields.io/badge/LinkedIn-dung--le430-A14B2A?style=flat&labelColor=1F1B17" alt="LinkedIn: dung-le430"></a>
  <a href="https://dungleportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-dungleportfolio.vercel.app-A14B2A?style=flat&labelColor=1F1B17" alt="Portfolio: dungleportfolio.vercel.app"></a>
  <a href="mailto:lechidung204@gmail.com"><img src="https://img.shields.io/badge/Email-lechidung204%40gmail.com-A14B2A?style=flat&labelColor=1F1B17" alt="Email: lechidung204@gmail.com"></a>
</p>

### Research project

**[Sepsis Early-Warning Models Across Two Hospitals](https://github.com/DungLe-304/sepsis-external-validation)** · [Project summary](https://dungle-304.github.io/sepsis-external-validation/)

Does a model that predicts sepsis at one hospital still work at another? I tested this on hourly records of 40,336 intensive-care patients from two US hospital systems ([PhysioNet 2019](https://physionet.org/content/challenge-2019/1.0.0/)).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/sepsis-auroc-dark.svg">
    <img src="assets/sepsis-auroc-light.svg" width="760" alt="AUROC with 95% confidence intervals. Tested on Hospital A: trained at the other hospital 0.744, both hospitals 0.813, same hospital 0.820. Tested on Hospital B: 0.751, 0.838, 0.846.">
  </picture>
</p>

<p align="center"><sub>AUROC measures how well a model ranks risk: 0.5 is chance, 1.0 is perfect. Lines show 95% confidence intervals.</sub></p>

- **The loss:** a model from the other hospital scored 0.08–0.10 lower in AUROC than one trained locally.
- **What helped:** training on both hospitals' data recovered about 92% of the gap, but it needed labeled records from about 16,000 local patients.
- **For patients:** at Hospital B, the combined model caught 82.0% of septic patients, up from 58.3%. At Hospital A, it caught about the same share, but alerts on non-septic patients fell from 71.4% to 47.9%.
- **Limits:** two hospitals, past records only, and never used in patient care.

### Other projects

| Project | What it does | Stack |
|:--|:--|:--|
| [RoofWatt](https://github.com/DungLe-304/roofwatt) | AI agent that screens 185 Houston office buildings and ranks the 171 large enough for solar by payback. Built in 36 hours with Khoa Nguyen at HackPrinceton Fall 2026. [Live demo](https://roofwatt.streamlit.app) | Python, LangChain, Streamlit |
| [Coding Agent Teamwork](https://github.com/DungLe-304/coding-agent-teamwork) | Open-source toolkit that lets Claude Code, OpenAI Codex and Google Antigravity hand off sessions, work in parallel, use helper agents and review each other's work in one repo. 150+ tests run by CI on Linux, macOS and Windows. | Bash, Git, GitHub Actions |
| [SAT & Graduation Rate Analysis](https://github.com/DungLe-304/graduation-rates-sat-analysis) | Found graduation rates 18.5 points lower at public than at private colleges with the same SAT (95% CI 10.3–26.8), using OLS on 47 U.S. colleges. | Python, statsmodels, SQL |
| [Supermarket Sales Analytics Dashboard](https://github.com/DungLe-304/supermarket-sales-analytics) | Tested data pipeline that feeds a [live dashboard](https://dungle-304.github.io/supermarket-sales-analytics/walmart_dashboard.html). Extends a public SQL tutorial. | dbt, Airflow, Docker, PostgreSQL |

### Experience

- **Data Analyst Intern, AI/Callbot team, VinSmart Future (Vingroup)**, May 2026 – August 2026
  - Traced Gemini's wrong-language transcripts mainly to running mode (100% of calls online vs. 52% offline) by transcribing 46 calls by hand and labeling each for noise.
  - Found that Gipformer's word error rate was about half of Gemini's (0.32 vs. 0.65) by scoring both on 35 clean calls.
  - Measured a higher average word error rate for customers than for agents (4.1% vs. 1.8%) across 27 calls by building a Pyannote pipeline that separates and scores each speaker.
- **Vice President, American Statistical Association, Truman State chapter:** run workshops on data cleaning (R, Python) and statistical modeling.
- **Teaching at Truman State:** Java I grader, and math tutor for 40+ students from Precalculus through Calculus II.
- **Chair of Finance, Community of College Entrepreneurs (CCE):** keep the budget and prepare funding requests.

### Recognition

- 3rd Place, Business Category, TruHacks x Boeing 2026, for [SyncShift](https://github.com/DungLe-304/TruHacks2026-Business)
- Finalist, Bulldog BITE 2026
- Emerging AI Engineer, CodePath AI201: Applications of AI Engineering

### Toolkit

**Methods:** external validation, calibration, bootstrap confidence intervals, SHAP, missing data, regression, hypothesis testing

<p><img src="https://skillicons.dev/icons?i=python,r,mysql,postgres,java,js,docker,git,github,vercel&theme=dark" alt="Python, R, MySQL, PostgreSQL, Java, JavaScript, Docker, Git, GitHub, Vercel"></p>

<p>
  <img src="https://img.shields.io/badge/pandas-3E352D?style=flat" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-3E352D?style=flat" alt="NumPy">
  <img src="https://img.shields.io/badge/scikit--learn-3E352D?style=flat" alt="scikit-learn">
  <img src="https://img.shields.io/badge/LightGBM-3E352D?style=flat" alt="LightGBM">
  <img src="https://img.shields.io/badge/SHAP-3E352D?style=flat" alt="SHAP">
  <img src="https://img.shields.io/badge/statsmodels-3E352D?style=flat" alt="statsmodels">
  <img src="https://img.shields.io/badge/dbt-3E352D?style=flat" alt="dbt">
  <img src="https://img.shields.io/badge/Airflow-3E352D?style=flat" alt="Airflow">
  <img src="https://img.shields.io/badge/Jupyter-3E352D?style=flat" alt="Jupyter">
  <img src="https://img.shields.io/badge/Chart.js-3E352D?style=flat" alt="Chart.js">
</p>

---

Currently: learning Transformer, CNN, RNN and diffusion architectures.
