<div align="center">

# Tola Adelase

### Data Analyst & Data Scientist · Power BI · Snowflake SQL · DAX · Python

Four years of subscription and recurring-revenue analytics at Sage. Open to BI and analytics engineering roles in Manchester (hybrid) or remote.

[Portfolio](https://tola-adelase.github.io/) · [LinkedIn](https://www.linkedin.com/in/adetola-adelase/) · [Soft Musing](https://axerhitta.substack.com/) · [Email](mailto:tola.adelase@gmail.com)

</div>

---

I own subscription and recurring-revenue reporting at Sage, working from Snowflake SQL and Power Query through to DAX and Power BI, with Python when a problem needs modelling. I care about defining measures clearly and checking the numbers behind the visual.

**Selected results from my professional work** (anonymised; data and code stay private):

| Project | Result |
| --- | --- |
| Governed upsell reporting | Replaced local trackers; an estimated 6–10 hours of reconciliation saved per reporting cycle |
| Revenue attrition dashboard | An estimated 150+ hours saved a year; showed losses were concentrated in a few products |
| CRM duplicate detection | Weighted fuzzy-matching model in Python; thousands of duplicate accounts flagged for exclusion from reporting |
| Opportunity win-probability model | Logistic regression with 0.88 ROC-AUC on held-out data |

My public projects below cover football analytics, experimentation and machine learning.

## Selected projects

### [Subscription ARR attrition: dbt + DuckDB](https://github.com/Tola-adelase/subscription-attrition-dbt)

**A public rebuild of how I model revenue loss, on synthetic data.** Raw billing events go through staging (latest version per event), into one cancellations-and-contractions fact table, then into a monthly mart with MoM, YoY, financial-year-to-date and a Contained / Stabilising / Escalating / Mixed status signal. 30 dbt tests include a reconciliation check, and the README has the Power BI model and DAX measures.

`dbt` `DuckDB` `SQL` `data modelling` `Power BI` · [code](https://github.com/Tola-adelase/subscription-attrition-dbt)

### [Football Match Lab](https://tola-adelase.github.io/football-match-lab.html)

**Try it in the browser.** Pick any two players from the 2022 World Cup final and semi-finals and compare their passes, shots, xG and pressures, as totals or per 90. Built on StatsBomb open data, with per-90 rates hidden below 30 minutes played so small samples can't mislead.

`Python` `JavaScript` `interactive visualisation` · [code](https://github.com/Tola-adelase/Tola-adelase.github.io)

### [Should the new landing page go live?](https://tola-adelase.github.io/ab-testing-case-study.html)

**Keep the existing page for now.** Across 290,584 analysed users, the new page converted at 11.88% against 12.04% for the old page. The test did not demonstrate an uplift. The case study explains the uncertainty and how excluding mismatched assignments could affect the comparison.

`Python` `hypothesis testing` `logistic regression` · [code](https://github.com/Tola-adelase/Analyze_ab_test_results-showcase-udacityproject)

### [What explains a player's FIFA valuation?](https://tola-adelase.github.io/football-case-study.html)

**A strong association deserves a closer look.** In 8,480 player records, release clause correlated with FIFA value at r = 0.97. My MSc project compared four regression approaches. The case study also examines overlapping evaluation sets and what stronger validation would require.

`Python` `web scraping` `regression` `model evaluation` · [code](https://github.com/Tola-adelase/predicting-market-value-of-football-players-using-machine-learning-algorithm)

### [Finding themes in article titles](https://tola-adelase.github.io/topic-modelling-case-study.html)

**Look beyond the score.** Across 8,000 Medium article titles, HDP had the highest saved coherence score. Reviewing its keywords showed why interpretability, stability and human evaluation also matter when choosing a topic model.

`Python` `Gensim` `NLP` `topic modelling` · [code](https://github.com/Tola-adelase/topic-modelling)

## Toolkit

| Area | Tools and methods |
| --- | --- |
| **Reporting** | Power BI, DAX, Power Query, Excel |
| **Data** | Snowflake SQL, dbt, Python, pandas, Microsoft Fabric |
| **Modelling** | scikit-learn, regression, statistical testing, NLP |
| **Build** | Git, Jupyter, HTML, CSS, JavaScript |

- **Education** — MSc Data Science and Computational Intelligence, Coventry University.
- **Learning** — Multiverse Data Fellowship Level 4, building on my postgraduate study and professional experience.

## Beyond the numbers

I write [Soft Musing by Tola](https://axerhitta.substack.com/) — reflections on life, growth and becoming. Away from data, there’s football, film, anime, music and finding somewhere good to eat.

---

Hiring for a BI or analytics role, or have a data question?

[**Say hello ↗**](mailto:tola.adelase@gmail.com) · [Explore my portfolio ↗](https://tola-adelase.github.io/)
