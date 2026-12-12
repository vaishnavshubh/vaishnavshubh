## Hi, I'm Shubh Vaishnav

**Data, analytics and applied AI**

I build the whole path from a team's question to a tool they use every week: cloud data pipelines, warehouses, dashboards, and AI that reads what people used to read by hand. 3.5 years as a client-facing business analyst, and an MS in Business Analytics and Information Management (STEM) from Purdue University.

[Portfolio](https://vaishnavshubh.github.io/) · [LinkedIn](https://www.linkedin.com/in/shubh-vaishnav/) · [Email](mailto:shubh.vaishnav.sv@gmail.com) · [All links](https://vaishnavshubh.github.io/links/)

---

### Featured professional projects

Three projects, start to finish: the problem, how it works, the architecture and the results, with the parts I built marked.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://vaishnavshubh.github.io/softball-analytics/"><img src="https://vaishnavshubh.github.io/images/thumbnails/softball-analytics.png" alt="Purdue Softball case study"></a>
<br><b><a href="https://vaishnavshubh.github.io/softball-analytics/">Purdue Softball: one warehouse for three tracking systems</a></b>
<br>GCP pipeline that brings Trackman, Rapsodo and HitTrax data into BigQuery behind the coaches' dashboard, predictions and scouting reports.
<br><sub><b>5M+</b> rows ingested · <b>400+</b> universities to scout · <b>20+ hrs</b>/week saved</sub>
</td>
<td width="33%" valign="top">
<a href="https://vaishnavshubh.github.io/prf-exposure-analytics/"><img src="https://vaishnavshubh.github.io/images/thumbnails/prf-exposure-analytics.png" alt="Purdue Research Foundation case study"></a>
<br><b><a href="https://vaishnavshubh.github.io/prf-exposure-analytics/">Cross-fund exposure: reading 5,000+ fund PDFs with an LLM</a></b>
<br>Azure platform that parses fund documents with the Claude API, checks the results and adds up exposure across every fund. I led the team and built the cloud infrastructure.
<br><sub><b>5,000+</b> PDFs parsed · <b>20+ hrs</b>/week saved · <b>40</b> students led</sub>
</td>
<td width="33%" valign="top">
<a href="https://vaishnavshubh.github.io/construction-delay/case-study/"><img src="https://vaishnavshubh.github.io/images/thumbnails/construction-delay.png" alt="Construction delay case study"></a>
<br><b><a href="https://vaishnavshubh.github.io/construction-delay/case-study/">Predicting construction delays three weeks before they happen</a></b>
<br>Warehouse, delay model and Power BI dashboard for weekly site planning, recreated end to end on synthetic data (<a href="https://github.com/vaishnavshubh/construction-delay">code</a>).
<br><sub><b>15%</b> fewer delays · <b>~$350K</b>/year saved · <b>3 weeks</b> of warning</sub>
</td>
</tr>
</table>

### Featured personal projects

| Project | What it does | Stack | Links |
| :-- | :-- | :-- | :-- |
| **Did ending remote work push federal employees out?** | Difference-in-differences study on public OPM data for 253 federal sub-agencies after the 2025 return-to-office memo, with every exit split by type and the result stress-tested. Hard-hit agencies lost more people, mostly through the deferred resignation offer rather than ordinary quits. | `Python` `SQL` `DuckDB` `Causal inference` `Tableau` | [Case study](https://vaishnavshubh.github.io/federal-rto-retention-study/) · [Dashboard](https://public.tableau.com/app/profile/shubh.vaishnav/viz/Return-to-officeandRetentionthe2025FederalMandate/Dashboard) · [Code](https://github.com/vaishnavshubh/federal-rto-retention-study) |
| **Which banks should a card network sign, and on what terms?** | Ranks 5,550 US banks and credit unions as card-issuing prospects from public FDIC, NCUA and Federal Reserve data, then prices each deal from both sides under three outcomes of the Durbin debit-cap court case. Mid-size institutions ($1B-$10B) hold 241 of the top 250 prospects. | `dbt` `BigQuery` `SQL` `Python` `Data Studio` | [Case study](https://vaishnavshubh.github.io/card-issuer-prospecting/) · [Dashboard](https://datastudio.google.com/reporting/3641876d-a56b-4fb7-b1eb-3eab1520eca4) · [Code](https://github.com/vaishnavshubh/card-issuer-prospecting) |
| **Should a bank approve this small-business default model?** | Builds a simple and a complex default model on 1.17 million real SBA loans, then reviews them like a credit officer and model validator: out-of-time tests, calibration, stability, segments and the Fed 2026 severe recession scenario. Verdict: approve the complex model for 7(a) loans once recalibrated, reject it for 504 loans. | `Python` `SQL` `BigQuery` `LightGBM` `Power BI` | [Case study](https://vaishnavshubh.github.io/sba-credit-model-review/) · [Dashboard](https://vaishnavshubh.github.io/sba-credit-model-review/#dashboard) · [Code](https://github.com/vaishnavshubh/sba-credit-model-review) |
| **Job-market data pipeline: 2,900+ hiring boards, scored by AI** | Cloud Run jobs that find hiring boards in the Common Crawl index, scrape them four times a day, filter with tested rules, join 740,000+ public employer records in BigQuery, and have Gemini score each new posting with its reasons and red flags. | `GCP` `Cloud Run` `BigQuery` `Python` `Gemini` `Common Crawl` | [Case study](https://vaishnavshubh.github.io/job-market-pipeline/) |
| **Bankruptcy risk model** | Scores how likely a company is to go bankrupt from its financial ratios on a heavily imbalanced dataset. Tuned XGBoost reached a mean AUC of 0.907, finishing 3rd of 53 teams. | `Python` `XGBoost` `scikit-learn` `pandas` | |

### Featured AI and LLM projects

| Project | What it does | Stack | Links |
| :-- | :-- | :-- | :-- |
| **Smart Factory Digital Twin Optimizer** | Three LangGraph agents read a factory twin, flag overloaded stations and propose concrete moves: rebalance work, stage kits, reallocate mobile robots. Served as an API and web UI. | `Python` `LangGraph` `FastAPI` `Docker` `Cloud Run` | [Demo](https://smart-factory-optimizer-655208899943.us-central1.run.app/) · [Code](https://github.com/vaishnavshubh/twin_factory_optimizer) |
| **FinLit: financial-literacy chatbot** | Walks early-career professionals through budgeting, credit, retirement and student loans. An LLM extracts facts, plain code runs the conversation phases and checks the data, and retrieval grounds the final plan. | `Python` `LLM` `RAG` `LangChain` `Streamlit` | [Demo](https://finlitchatbot.streamlit.app) · [Code](https://github.com/vaishnavshubh/chatbot) |

More on my portfolio's [AI projects page](https://vaishnavshubh.github.io/ai-projects/).

### Experience

- **Data Science Researcher**, Purdue Research Foundation, Office of Investments · Jun–Aug 2026
- **Sports Analytics Intern**, Purdue Athletics, Softball · Jan–Mar 2026
- **Business Analyst**, Alliant Infotech · Jan 2022 – Jun 2025
- **MS, Business Analytics and Information Management (STEM)**, Purdue University · Aug 2026

### Skills

- **Data engineering:** `Python` `SQL` `dbt` `ETL / ELT` `Data warehousing` `DuckDB` `Web scraping` `APIs` `Data validation` `pytest` `pandas` `NumPy`
- **Cloud and deployment:** `BigQuery` `Cloud Run` `Cloud Scheduler` `Cloud Storage` `Azure Data Lake` `Azure SQL` `Docker` `GitHub Actions` `FastAPI` `Streamlit` `Git and GitHub`
- **Analytics and BI:** `Power BI and DAX` `Tableau` `Looker Studio` `Shiny for Python` `Excel` `Dashboards` `Exploratory analysis` `A/B testing`
- **Statistics and modeling:** `Causal inference` `Difference-in-differences` `Event studies` `Regression` `statsmodels` `Forecasting` `Clustering` `Model validation` `Stress testing` `SHAP`
- **Applied AI and ML:** `LLM document parsing` `Claude API` `Gemini` `RAG` `Multi-agent systems` `LangGraph` `LangChain` `LightGBM` `XGBoost` `scikit-learn`
- **Working with people:** `Requirements discovery` `Client liaison` `Stakeholder interviews` `Team leadership` `User training` `Documentation`

---

The quickest way to reach me is [email](mailto:shubh.vaishnav.sv@gmail.com) or [LinkedIn](https://www.linkedin.com/in/shubh-vaishnav/). Want to walk through one of my projects? [Book a time](https://calendar.app.google/M8kzPVZa2xcadzhq6).
