# BIORADAR - Biotech Intelligence Agent

An autonomous agent that monitors the US biotech sector using exclusively public and free data sources, detects material events, and generates analyst memos. An end-to-end vertical AI pipeline built on zero-cost infrastructure.

## What It Does

Maintains an up-to-date intelligence overview of approximately 50 publicly listed biotech companies:

- **Catalyst Calendar** - Scheduled clinical trial readouts (ClinicalTrials.gov) and FDA decisions (PDUFA dates extracted from 8-K filings).
- **Material Event Detection** - Classifies 8-K filings (clinical readouts, regulatory decisions, designations) and assigns sentiment.
- **Cash Runway** - Estimates the remaining cash runway in months for each company (10-Q filings via SEC EDGAR).
- **Dilution Alerts** - Cross-references equity offerings (424B filings) with companies having short cash runways.
- **Insider Activity** - Monitors open-market insider purchases (Form 4 filings).
- **Analyst Memos** - Generates natural-language summaries using an LLM, based on extracted facts.
- **Dashboard** - A static website presenting all collected intelligence.

## Data Sources

All sources are public and free to access.

| Source | Data |
|---|---|
| SEC EDGAR | 8-K, Form 4, 10-Q, 424B filings |
| ClinicalTrials.gov v2 | Clinical trials, statuses, completion dates |
| yfinance | Stock prices, market capitalization |
| Groq (free LLM tier) | Analyst memo generation |

## Architecture

```text
agent/
|-- config.py         # Company universe and identifiers
|-- db/
|   `-- database.py   # SQLite schema (agent state)
|-- ingest/           # 6 incremental data ingestion modules
|   |-- ingest_8k.py
|   |-- ingest_trials.py
|   |-- ingest_prices.py
|   |-- ingest_fundamentals.py
|   |-- ingest_insiders.py
|   `-- ingest_dilution.py
|-- detect/
|   `-- detect_8k.py  # Event detection from filing text
`-- report/           # Calendar, company profiles, memos, website
    |-- calendar.py
    |-- onepager.py
    |-- memo.py
    `-- site.py

run.py                # Entry point: python run.py <command>
```

The agent is stateful and incremental: each run processes only new data since the previous execution, with its state stored in SQLite.

It is designed to run continuously through GitHub Actions.

## Usage

```bash
python run.py init         # Initialize database and resolve company universe
python run.py update       # Update all data sources incrementally
python run.py calendar     # Display the catalyst calendar
python run.py profile MDGL # Display a company profile
python run.py memos groq   # Generate analyst memos using an LLM
python run.py site         # Generate the dashboard
```

The LLM API key is stored in a local `.env` file, which is never committed to the repository.

## Automation

The agent runs autonomously on GitHub servers through GitHub Actions, rather than on the author's local machine.

The local computer can remain switched off while updates continue to run in the cloud.

A scheduled workflow using cron runs daily. During each execution, GitHub provisions a temporary runner that:

1. Checks out the repository code and database.
2. Runs incremental data ingestion, retrieving only new information from the sources.
3. Regenerates the dashboard.
4. Commits the updated database.
5. Republishes the website through GitHub Pages.

```text
GitHub Actions (daily cron)
    -> Checkout code + database
        -> run.py update fast   (incremental data ingestion)
            -> run.py site      (dashboard regeneration)
                -> Commit updated database + publish to GitHub Pages
```

The database is versioned within the repository (approximately 1.6 MB), allowing each execution to resume from the previous state and process only incremental changes. This makes daily runs take minutes rather than hours.

### Design Decisions and Limitations

- **Versioned state:** `data/agent.db` is versioned instead of being rebuilt from scratch on every run. Trade-off: Git history accumulates database versions, but executions are faster and more robust.
- **Best-effort scheduling:** GitHub's scheduler may delay a run or, rarely, skip one during periods of high load. This is not critical for daily-frequency data.
- **Inactivity suspension:** GitHub suspends scheduled workflows in repositories without commits for approximately 60 days. They can be reactivated through any commit or manual execution.
- **Secrets management:** The LLM API key is never stored in the source code. It is stored as an encrypted repository secret (`GROQ_API_KEY`) and injected into the environment only during execution.
- **LLM usage limits:** Groq's free tier has a daily request limit. Memo generation accounts for this by processing requests in batches and using deterministic template-based fallbacks.

The workflow can also be triggered manually through the **Actions** tab using **Run workflow**, allowing an immediate update when needed.

## Methodological Note — Project Origins

This project originally began as an investigation into whether alpha (returns above the market) could be extracted from freely available public biotech data.

After extensive testing with anti-overfitting safeguards — including train/holdout splits, permutation tests and difference-in-differences analysis — the honest conclusion was that no exploitable directional signal could be identified in public data. This result is consistent with the market efficiency hypothesis for widely available information.

The value of the current agent is not in predicting the market, but in reducing an analyst's uncertainty: aggregating, synthesizing and flagging material developments faster and with broader coverage than could reasonably be achieved manually.

It is a research intelligence tool designed to support human review, not an investment recommendation system.

---

*Automated classification based on public data. This system does not constitute financial advice.*

