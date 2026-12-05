BIORADAR — Biotech Intelligence Agent
An autonomous agent that monitors the US biotech sector using exclusively public and free data, detects material events, and generates analyst memos. An end-to-end vertical AI pipeline built on zero-cost infrastructure.
What It Does
BIORADAR maintains a continuously updated intelligence overview of approximately 50 publicly listed biotech companies:
- Catalyst calendar — scheduled clinical-trial readouts from ClinicalTrials.gov and FDA decisions, including PDUFA dates extracted from 8-K filings.
- Material event detection — classifies 8-K filings covering trial readouts, regulatory decisions, and designations, including sentiment analysis.
- Cash runway — estimates the remaining months of cash for each company using 10-Q filings from SEC EDGAR.
- Dilution alerts — cross-references equity offerings (424B filings) with companies reporting short cash runways.
- Insider activity — monitors open-market insider purchases reported in Form 4 filings.
- Analyst memos — uses an LLM to produce natural-language summaries based on extracted facts.
- Dashboard — a static website presenting the collected intelligence.
Data Sources
All data sources are public and free to access.
Source	Data
SEC EDGAR	8-K, Form 4, 10-Q, 424B filings
ClinicalTrials.gov v2	Clinical trials, statuses, and completion dates
yfinance	Share price and market capitalization
Groq (free LLM tier)	Analyst memo generation


Architecture
agent/
|-- config.py             # Company universe and identification
|-- db/
|   `-- database.py       # SQLite schema (agent state)
|-- ingest/               # 6 incremental ingestion modules (one per source)
|   |-- ingest_8k.py
|   |-- ingest_trials.py
|   |-- ingest_prices.py
|   |-- ingest_fundamentals.py
|   |-- ingest_insiders.py
|   `-- ingest_dilution.py
|-- detect/
|   `-- detect_8k.py      # Text-based event detection
`-- report/               # Calendar, one-pagers, memos, and website
    |-- calendar.py
    |-- onepager.py
    |-- memo.py
    `-- site.py

run.py                    # Entry point: python run.py <command>
The agent is stateful and incremental: each run processes only new information since the previous run, with state stored in SQLite. It is designed to run continuously through GitHub Actions.
Usage
python run.py init         # Initialize the database and resolve the company universe
python run.py update       # Incrementally update all data sources
python run.py calendar     # Display the catalyst calendar
python run.py profile MDGL # Display a company profile
python run.py memos groq   # Generate LLM-powered memos
python run.py site         # Generate the dashboard
The LLM API key is stored in a local .env file, which is never committed to version control.
Automation
The agent runs autonomously on GitHub's servers through GitHub Actions, not on the author's computer. The local machine can be turned off; updates still run in the cloud.

A scheduled cron workflow runs daily. Each run starts a temporary machine that:
1. Checks out the repository code and database.
2. Runs incremental ingestion, fetching only new information from the sources.
3. Regenerates the dashboard.
4. Commits the updated database.
5. Republishes the website through GitHub Pages.
GitHub Actions (daily cron)
  -> checkout code + database
     -> run.py update fast   (incremental source ingestion)
        -> run.py site       (regenerate dashboard)
           -> commit updated database + publish to GitHub Pages
The database is versioned in the repository (approximately 1.6 MB), so each run starts from the previous state and processes only the delta. This keeps daily runs short (minutes rather than hours).
Design Decisions and Limitations
- Versioned state. data/agent.db is versioned instead of being rebuilt from scratch on every run. Trade-off: the Git history accumulates database versions, but runs are faster and more robust.
- Best-effort cron scheduling. GitHub's scheduler may delay a run or, rarely, skip one during periods of high load. This is not material for daily-frequency data.
- Inactivity pause. GitHub suspends scheduled workflows in repositories with no commits for approximately 60 days. A new commit or a manual run reactivates them.
- Secrets. The LLM API key is never stored in the code. It is kept as an encrypted repository secret (GROQ_API_KEY) and injected into the environment only during execution.
- LLM limits. Groq's free tier has a daily request limit. Memo generation respects this limit by processing in batches and using a deterministic template-based fallback.
The workflow can also be triggered manually (Actions tab -> Run workflow), which is useful for forcing an immediate update.
Methodological Note
This project began as an investigation into whether alpha (returns above the market) could be extracted from free public biotech data. After extensive testing with anti-overfitting safeguards — train/holdout splits, permutation tests, and difference-in-differences — the honest conclusion was that no exploitable directional signal could be found in public data. This result is consistent with the market-efficiency hypothesis for widely available information.

The agent's value is not in predicting the market, but in reducing an analyst's uncertainty: aggregating, synthesizing, and flagging material information faster and with broader coverage than a person could manage manually. It is a research tool with human review, not an investment recommendation system.
Automated classification based on public data. This project does not provide investment advice.

