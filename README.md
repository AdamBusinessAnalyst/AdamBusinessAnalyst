# Hi, I'm Adam Peterson 👋

Analyst in Vilnius, Lithuania, working at the intersection of **data analysis and AI automation**. I build things that answer an ops question with numbers, then automate the follow-up: SQL, Python, the Claude API with tool use, and n8n.

---

## Featured Projects

### 🤖 [nordpay-ops-agent](https://github.com/AdamBusinessAnalyst/nordpay-ops-agent)
LLM ops assistant for payment-terminal support. An agent asks *"Why didn't this merchant get paid yesterday?"* and Claude checks payouts, terminals, orders, shipments and tickets through **7 parameterised SQL tools** (the model never writes SQL), answers with evidence, and proposes follow-up actions that a human approves before **n8n** runs them. FastAPI UI, traced tool calls, 11 tests that run without an API key.

`Python` · `Claude API (tool use)` · `FastAPI` · `SQLite` · `n8n`

---

### 📈 [cc-analytics: does QA coaching reduce repeat contacts?](https://github.com/AdamBusinessAnalyst/cc-analytics)
Difference-in-differences on CXone-style QA scorecard data (synthetic, 125k contacts). Coaching cut the 7-day repeat-contact rate by **2.94 pp (95% CI −5.18 to −0.80)**, and only the *Resolution* section of the scorecard predicts repeats (r = −0.70). Includes bootstrap CIs, an ops-manager recommendation and Power BI DAX measures.

`Python` · `pandas` · `Plotly` · `Causal inference` · `DAX`

---

### 📞 [POS Support Call Driver Analysis](https://github.com/AdamBusinessAnalyst/POS-Support-Call-Driver-Analysis)
What drives support workload for a restaurant POS product? Hardware is 38% of tickets but **61% of agent time**, taking 4.7x longer to resolve than operational requests. Menu changes and supply orders (32% of tickets) are the self-service opportunity.

`Python` · `pandas` · `Support Operations`

---

### 🧹 [csv-cleaner](https://github.com/AdamBusinessAnalyst/csv-cleaner)
CLI that profiles a messy CSV/Excel file, asks Claude for a cleaning plan as structured JSON (validated with Pydantic), and applies the automatable steps. Offline tests with a mocked API client.

`Python` · `Claude API` · `Pydantic` · `pandas`

---

### 🔍 [Vinted Visibility in AI Search (AEO)](https://github.com/AdamBusinessAnalyst/Vinted-Visibility-in-AI-Search-An-AEO-Analysis-for-Men-s-Blazers)
SQL framework for measuring how often AI shopping answers recommend Vinted vs eBay and Depop, and whether structured listing titles get picked up more. Runs end to end on a seeded simulated dataset, ready for real logged AI answers.

`SQL` · `Data modelling` · `Answer Engine Optimization`

---

### More
- [Excel Data Quality Autocheck](https://github.com/AdamBusinessAnalyst/Excel-Data-Quality-Autocheck): null, duplicate and type checks for Excel/CSV files from the command line.
- [IBM Data Analyst Capstone](https://github.com/AdamBusinessAnalyst/IBM-Data-Analytics): API and web-scraping data collection notebooks.

---

## Tech Stack

**Analysis:** SQL (PostgreSQL, SQLite) · Python (pandas, NumPy) · Excel
**AI & automation:** Claude API (tool use, structured output) · n8n · FastAPI
**Visualization:** Power BI · Plotly · Matplotlib · Seaborn · Looker Studio
**Workflow:** Git · GitHub Actions · pytest · Jupyter

---

## Certifications

- IBM Data Analyst Professional Certificate (Coursera, 2025)
- DataCamp: SQL, Excel, Python
- BBA, LCC International University

---

📬 Open to data analyst and AI automation roles in Vilnius. [Connect on LinkedIn](https://www.linkedin.com/in/adampeterson1)
