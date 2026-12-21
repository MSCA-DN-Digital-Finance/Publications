# DIGITAL · Publications and working papers

Publication and collaboration catalogue for doctoral candidates in the MSCA Digital Finance network.

- [Publications and preprints](https://msca-dn-digital-finance.github.io/Publications/)
- [Working papers](https://msca-dn-digital-finance.github.io/Publications/working-papers.html)
- [Research resources home](https://msca-dn-digital-finance.github.io/)

## Submit and approve a record

Use **Add paper** on the website, or **Suggest an update** on a record. The form prepares a structured GitHub issue with the same `kind`, `action`, `record` format as the data inventory. Submit the issue after reviewing the JSON. Save draft and JSON download are available.

A maintainer with write, maintain or admin access reviews the issue and adds **`publication-approved`**. The approval workflow validates the proposal, updates its CSV and this generated index, commits to `main`, dispatches a Pages deployment, adds **`publication-applied`**, and closes the issue. No manual CSV editing or personal access token is needed.

Working paper collaboration requests use the on-site form and the `collaboration-approved` label. See the collaboration section below.

The issue body must contain exactly one fenced `json` proposal. Paste attachment-only proposals into the body before approval. If the issue changes after approval, review it and remove/re-add the label. Invalid records leave the inventory unchanged. For a transient failure after the CSV commit, rerun the workflow: proposal hashes prevent duplicate imports. See **Actions → Apply approved research proposal** for failures and commit links. A successful approval requests deployment; the Pages workflow confirms publication.

## Working paper collaboration

Use **Request to collaborate** on a working paper card. The on-site form selects
one or more requesting IRPs from the shared directory and asks for a proposed
contribution. It prepares a GitHub issue, just like a record edit. No external
contact/profile URL is needed. Requests are published after a maintainer verifies
the IRP association and applies `collaboration-approved`.

`data/collaboration-requests.csv` stores reviewed requests and their working-paper
references. Cards show **Collaboration requests** separately from accepted
**Collaborating IRPs**, with names, IRP profile links, contributions and the issue
discussion. Acceptance is reviewed with the paper's authors and does not add
coauthors automatically. **Update request** supports `requested`, `accepted`,
`declined` and `withdrawn`; declined/withdrawn requests remain in the record history
and are omitted from active card lists. New requests require an open, active paper
and cannot target the paper owner's IRPs. Only one active request per paper/IRP is
allowed. Request updates preserve the target paper and IRPs.

The approval workflow uses the actual issue URL and submitter's GitHub handle;
request authorship/IRP affiliation is reviewed by maintainers. The issue is closed
with `collaboration-applied` after import and deployment dispatch. Reruns are
idempotent. Draft saving and a JSON download are available. The old `contact_url`
column is retained for compatibility and is no longer required or displayed.
Collaboration data is included in the public `data/research.json` export.

## Data and metadata

`data/publications.csv` contains curated journal articles, conference papers, preprints, book chapters and other outputs. `data/zenodo-publications.csv` is the generated community metadata cache. The site combines both, giving curated records precedence by normalized DOI or stable ID. Its downloadable `data/publications.csv` and BibTeX contain the combined catalogue. `data/working-papers.csv` contains research ideas and work in progress. Records include stable IDs, IRP numbers, doctoral candidate names, all authors, title, year, subjects, a short summary, paper/code/data links, metadata update date and provenance. Multiple IRPs, names, authors and subjects use semicolons.

Publications also include venue, DOI, preprint URL, volume, issue, pages/article number, publication date, access status, licence and an optional public researcher profile. DOIs are normalized and must be unique; update a preprint record when adding its publication details rather than duplicating the same DOI. A separate preprint URL can link the earlier version.

Working papers include stage, `open_to_collaborate` (`yes`/`no`), a description of collaboration needs, optional related publication IDs, and an on-site collaboration request button. Open collaboration requires a description of the contribution being sought. A public draft is optional. Mark completed work accordingly and link its resulting publication; do not mislabel unpublished work as a published article.

Publication types: `journal-article`, `conference-paper`, `preprint`, `book-chapter`, `other`. Working stages: `idea`, `in-progress`, `draft`, `under-review`, `paused`, `completed`. Access values: `open-access`, `subscription`, `unknown`. Use `YYYY-MM-DD` for `last_updated`, `YYYY-MM` or `YYYY-MM-DD` for publication dates, and four-digit years. A journal/conference/book venue is required for the corresponding publication type. Working papers require a summary. Leave unknown optional metadata blank.

All published metadata is public. Use public profiles instead of private contact details. Do not upload copyrighted full texts, credentials or private manuscripts to an issue; link to a permitted public version instead. The network funding acknowledgement does not assert that every listed paper received the same grant.

## Daily Zenodo sync

**Sync Zenodo publications** (`.github/workflows/sync-zenodo.yml`) runs daily at **05:23 UTC**, and supports **Actions → Sync Zenodo publications → Run workflow**. It reads published records from the [digitalfinance community](https://zenodo.org/communities/digitalfinance/) using Zenodo's public [Records API](https://developers.zenodo.org/#records). No Zenodo API key, personal access token or additional GitHub secret is required. GitHub supplies `GITHUB_TOKEN` automatically to commit changes and dispatch the existing Pages workflow.

The importer requests only `publication` records and their latest versions, with pagination, an identifiable User-Agent, request timeouts and retries for rate limits or temporary server errors. Datasets, software and presentations are excluded. It imports metadata and links; it does not download files. IDs use `zenodo-<conceptrecid>` to stay stable across versions. Duplicate DOIs in the feed use the most recently modified source record. Source modification dates make identical syncs produce no data commit.

The cache mirrors the current community publications: removed records disappear from the feed on the next successful sync. Curated publications and working papers are preserved. Failed requests, incomplete pagination and invalid metadata leave the cache unchanged. The complete candidate cache is validated before atomic replacement. A successful sync refreshes this index, commits changed data and explicitly dispatches Pages, since bot commits do not trigger push workflows. A rerun also requests deployment when metadata is unchanged.

Zenodo creators are matched against the shared candidate dictionary by ORCID or exact full name (allowing name order, punctuation and accent differences). This fills `irp_numbers`, `researcher_names` and the public researcher link. Initials, partial names, conflicting ORCIDs and ambiguous names are not guessed; unmatched records retain blank assignments and display **IRP not assigned**. Missing subjects or venues also stay blank. To enrich a feed record, use **Suggest an update** and the existing approval process. This creates a curated override with the same stable ID that future syncs preserve. Correct bibliographic errors in Zenodo to refresh the source, or create an override for the catalogue. Do not edit the generated cache by hand.

## Shared people and IRP profiles

The **Open Software** catalogue indexes code supporting published and working papers. Software records can link this catalogue's stable paper IDs or external paper URLs. Paper details display reverse links to matching software when the published software feed is available; publication builds continue to work independently.

`data/people.json` is a validated snapshot of the organization hub's [canonical directory](https://github.com/MSCA-DN-Digital-Finance/MSCA-DN-Digital-Finance.github.io/blob/main/data/people.json), built from the network website. The daily Zenodo workflow refreshes it before importing records. To refresh locally, run `python3 scripts/directory.py --sync` after the canonical dictionary is merged into the hub's `main` branch. No credentials are needed for this public read.

Site builds resolve candidate names and project titles from IRP numbers, so the publication and working-paper pages, filters and exports use the same names as the data catalogue. The published `/data/research.json` feed contains both collections for the hub's individual IRP pages. Downloaded publication CSVs also include `irp_titles`. Every record links back to its IRP profile at `/irps/irp-N.html`. Contribution forms suggest known IRPs and fill the corresponding candidate names. Research summaries are edited in the hub repository, separately from paper metadata.

To activate the schedule, merge the workflow into `main`, enable GitHub Actions and allow its `GITHUB_TOKEN` to write repository contents and dispatch workflows. Branch rules must permit the bot's commits; the workflow does not bypass protections. Pages must already be configured as described below. The schedule uses UTC year-round, and GitHub may delay scheduled runs.

For a local preview or sync (Python standard library only):

```sh
python3 scripts/sync_zenodo.py          # Fetch and validate without changing files
python3 scripts/sync_zenodo.py --write  # Refresh the local metadata cache
python3 update_README.py
python3 scripts/build_site.py
```

## Development and deployment

Python 3.9+ and its standard library are sufficient to build. The site uses no third-party runtime, fonts, analytics or API credentials.

```sh
python3 scripts/build_site.py
python3 -m unittest discover -s tests -v
python3 update_README.py
python3 -m http.server 8000 --directory _site
```

For an optional local import:

```sh
python3 scripts/import_proposal.py /path/to/proposal.json
python3 scripts/import_proposal.py /path/to/proposal.json --write
```

Updates merge provided fields; empty supplied values clear them. Failed validations and dry-runs never touch the live CSV. Approved changes are checked in a disposable workflow checkout, never by running issue-supplied code. Direct pushes to `main` must be permitted for the approval workflow; protections are not bypassed.

Enable **Settings → Pages → Source → GitHub Actions**. `pages.yml` builds/tests pull requests and deploys `main`. Relative asset links work under `/Publications/`. Shared navigation points to the organization landing site and the data inventory, maintained in separate repos. Generated `_site/` is ignored.

The first paper's citation was verified using [Crossref's DOI record](https://api.crossref.org/works/10.1016/j.knosys.2025.114449) and [Elsevier's article metadata](https://api.elsevier.com/content/article/pii/S0950705125014881). The IRP 14 association was supplied by the author; subject tags are editorial. No working papers were invented to populate the empty section.

<!-- BEGIN RESEARCH -->
33 publication/preprint record(s); 11 working paper(s).

| Title | IRP | Year | Type |
| --- | --- | --- | --- |
| [Enhancing large language models for bitcoin time series forecasting](https://www.sciencedirect.com/science/article/pii/S0950705125014881) | 14 | 2025 | journal-article |
| [Applications of interpretable and explainable machine learning in insurance pricing](https://link.springer.com/article/10.1007/s44163-026-02980-9#citeas) | 16 | 2026 | journal-article |
| [Hierarchy Aware Probabilistic Forecasting : Methodology and Application to Private Debt Market](https://zenodo.org/records/24163414) | 14 | 2025 | preprint |
| [Finance professionals' demands on AI: beyond accuracy and explainability](https://zenodo.org/records/24165581) | 9 | 2026 | journal-article |
| [Investigating explainable artificial intelligence in financial time series modeling](https://zenodo.org/records/24165806) | 16 | 2026 | journal-article |
| [Identifiable Regime Detection in Pension-Fund Networks via Sticky Hidden Markov Models](https://zenodo.org/records/24191657) | 11 | 2026 | journal-article |
| [A Multimodal Vision-Language Framework for Financial Anomaly Detection](https://zenodo.org/records/24194418) | 7;8;12 | 2026 | conference-paper |
| [Quantile regression–PCA framework in portfolio selection process](https://zenodo.org/records/24195204) | 11 | 2026 | journal-article |
| [Can Foundation Models Manage Risk? Zero-Shot VaR and ES Forecasting with Conformal Calibration in CEE Markets](https://zenodo.org/records/24196056) | 7;8;12 | 2026 | journal-article |
| [Cryptocurrencies in a Changing Financial Landscape: A Systematic Review](https://zenodo.org/records/24196269) | 8 | 2025 | conference-paper |
| [Sustainability of DeFi Carry Trading Using Stablecoins](https://zenodo.org/records/24198790) | 15 | 2026 | other |
| [Cryptocurrency Market Analysis: Insights from Metcalfe's Law and Log-Periodic Power Laws](https://zenodo.org/records/24199156) | 15 | 2025 | other |
| [In the beginning was the Word: LLM-VaR and LLM-ES](https://zenodo.org/records/24199360) | 15 | 2026 | journal-article |
| [Recalibrating Tail Risk Forecasts under Temporal Dependence](https://zenodo.org/records/24199645) | 15 | 2026 | other |
| [BitMood: AI analysis of Bitcoin trends via Facebook emotions](https://zenodo.org/records/24207689) | 7 | 2026 | journal-article |
| [Causal Analysis for Time Series Foundation Models](https://zenodo.org/records/24277474) | 1 | 2026 | preprint |
| [Reinforcement Learning in Finance: A Systematic Literature Review of Research Frontiers and Methodological Trends](https://zenodo.org/records/24278153) | 1 | 2026 | preprint |
| [A Technical Introduction to Reinforcement Learning](https://zenodo.org/records/24278254) | 1 | 2024 | other |
| [Causal Analysis of Financial Time Series Pattern Preservation in Time Series Foundation Models](https://zenodo.org/records/24278430) | 1 | 2026 | conference-paper |
| [A Survey on Current Practices for Time Series Foundation Model Evaluation](https://zenodo.org/records/24282220) | 1 | 2026 | preprint |
| [Sustainability-Related Risks in Credit Risk Modeling: Evidence, Limitations, and the Role of Machine Learning](https://zenodo.org/records/24365791) | 2 | 2026 | preprint |
| [Integrating Physical Climate Hazards into Real Estate Collateral Valuation; A Stochastic Multi-Hazard Framework](https://zenodo.org/records/24365875) | 2 | 2026 | preprint |
| [Do Established Cryptocurrency Findings Survive Extended Data?](https://zenodo.org/records/24366570) | 7;8 | 2026 | preprint |
| [Financial Risk Meters in Taiwan's High-Cap Sectors](https://zenodo.org/records/24366583) | 8 | 2025 | preprint |
| [Racing the News: Nanosecond Market Microstructure at Eurex and CME](https://zenodo.org/records/25487288) | 12 | 2026 | preprint |
| [AI Listening to Central Banks: From Words to Markets and Macroeconomic Outcomes](https://zenodo.org/records/24374719) | 12 | 2026 | preprint |
| [LLM-Driven Stock Prediction: Capturing Market Trends with LLaMA](https://zenodo.org/records/24374971) | 12 | 2025 | other |
| [Quantlet: the code snippet knowledge platform](https://zenodo.org/records/24376862) | 7 | 2026 | journal-article |
| [ESG-Aware Asset Selection and Portfolio Optimization: A Comparative Study of Multi-Criteria Decision-Making Methods](https://zenodo.org/records/24377098) | 7;8;12 | 2026 | other |
| [Do Investors Buy Innovation: Market Responses to Ethereum Development Milestones](https://zenodo.org/records/24377404) | 7 | 2026 | other |
| [AI-Based Financial Recommender Systems: A Systematic Review of Methods, Evaluation Practices, and Open Challenges](https://zenodo.org/records/24469999) | 4 | 2026 | preprint |
| [Decarbonizing the S&P 500: sectoral trade-offs under tracking-error constraints](https://zenodo.org/records/25003271) | 17 | 2026 | journal-article |
| [ReSHAP: A Redundancy-Weighted Generalization of Shapley Attribution - Extended Version](https://zenodo.org/records/25227959) | 16 | 2026 | other |
| Polymarked: Imporving physical density estimation with prediction markets | 14;15;8;7;12 |  | in-progress |
| Hierarchical Morphology Search | 14 | 2026 | in-progress |
| Scaling Tabular Foundation Models for Credit Scoring | 14 | 2026 | in-progress |
| Resolving the Duplicate-Feature Paradox with ReSHAP: A Redundancy-Weighted Generalization of Shapley Attribution | 16 | 2026 | under-review |
| Applications of Interpretable and Explainable Machine Learning in Insurance Pricing | 16 | 2026 | under-review |
| Evaluating Explainable Artificial Intelligence Methods for Financial Time Series Forecasting | 16 | 2027 | in-progress |
| Can Large Language Models Construct Risk-Appropriate and Efficient Portfolios? | 16;4 | 2027 | in-progress |
| [Developing a Scale of Public Explanation Needs for AI-Assisted Financial Applications](https://github.com/MSCA-DN-Digital-Finance/WP3_eXplainable_and_Fair_AI/blob/main/IRP9/Papers/Public_Survey___IRT_Method.pdf) | 9 |  | in-progress |
| “More than a SHAP chart”: A Ground-Up Evaluation Criteria for Financial Supervisors | 9 |  | in-progress |
| [Reciprocity Propensity Scores: An ML-based Framework for Non-monetary Economies](https://github.com/MSCA-DN-Digital-Finance/WP3_eXplainable_and_Fair_AI/blob/main/IRP9/Papers/Sarafu_Reciprocity_Score_WIP_Proposal.pdf) | 9 |  | in-progress |
| Explainable AI is a deadend: The Case for Open-Access Mandates and CopyLeft AI | 9 |  | idea |
<!-- END RESEARCH -->
