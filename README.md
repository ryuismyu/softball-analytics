# Collegiate Softball Analytics

Three tools for a collegiate softball team's coaching staff: a HitTrax data pipeline that runs without anyone uploading files, a whiff prediction model for any pitcher–hitter matchup, and "Ask the Data", a chat tool that answers questions from the team's own pitch and hit data.

This repo is the write-up. The code works on the team's private data, so it isn't published here.

---

## Objectives

A team last spring built one dashboard for TrackMan, Rapsodo and HitTrax data, coach-ready PDF reports (used in games by late March), and a prediction tab. The dashboard is a web app hosted on Google Cloud Run. From August to December 2026 we set out to fill three gaps:

| Objective | Result |
|---|---|
| 1. Get HitTrax data into the dashboard without manual uploads | Done. HitTrax files now reach Google Cloud on a schedule the staff choose. Staff time drops from 1–2 hours a week to about 5 minutes, which is spent requesting exports. |
| 2. Give coaches whiff odds for a specific pitcher against a specific hitter | Done. A logistic regression model with spline features predicts the chance a hitter misses when she swings, by pitch type. Grouped five-fold cross-validation gave ROC-AUC 0.8689 and PR-AUC 0.5762. |
| 3. Let staff ask questions in plain English and get answers from their own data | Done. "Ask the Data" answers in a table or graph for about $0.005 a question. |

The whole system costs **$35 a month** to run (from the cloud billing total).

## Data and privacy

The tools use three sources provided by the partner, a collegiate softball team:

- TrackMan pitch data (`trackman_all.csv`)
- Rapsodo data (`consolidated_rapsodo.csv`)
- HitTrax data (`hittrax_all.csv`)

None of the source files are in this repository. No identifiable player information is shared outside the team: the HitTrax pipeline is fully private, and "Ask the Data" sees players only as codes, with names shown on screen only after a staff member logs in.

**Synthetic data:** during development we first ran the code on fake data to check that everything worked before using real data. That data was not saved, and no source or sample data is included in this repository.

---

## Methodology

### 1. HitTrax pipeline

Before this project, staff downloaded HitTrax exports and uploaded them by hand. The pipeline runs in four steps:

1. **HitTrax** sends the export email.
2. **Gmail:** a filter labels the new email.
3. **On schedule:** a scheduled job runs on the days and time the staff choose. The scheduler is a Google Apps Script time-driven trigger. The control panel creates and updates the trigger whenever staff save a schedule.
4. **Cloud:** the file is saved to Google Cloud, replacing the old one.

Staff set the schedule themselves by ticking days, picking a time window and saving. The scheduler starts the run at some point in that window (times are in the team's local time zone). A "Process emails now" button uploads any labeled email right away without changing the schedule. Safety checks run before any data is replaced. Each email must come from the approved HitTrax sender. Its subject must match the expected format (player name plus a date range made of real calendar dates). It must carry exactly one attachment named data.csv, and that file must be a readable CSV with a header row and at least one data row. Player names are standardized, so a file replaces that player's existing file instead of creating a duplicate. If any check fails, nothing in storage changes. The email is labeled as an error, and staff get one summary email that gives the reason for each failure.

How we validated it: We built and tested the full pipeline on a separate test Gmail account and test storage bucket before touching production. We also ran simulations with mocked Gmail and Cloud Storage. They covered processing order (the newest export wins), a 130-email backlog handled across automatic follow-up runs, and a mass upload failure that produced one summary alert instead of 130. We then ran a live acceptance test with the coaching staff present, and confirmed that the pipeline's authorization still worked after more than 7 days.

### 2. Whiff prediction

**Question the model answers:** if this hitter swings at this pitch, how likely is she to miss? It does not predict whether she swings.

**Inputs:**

- **The pitch:** speed, break and release point
- **The location:** where it crosses the zone and how close it is to the edge
- **The count:** balls, strikes and the pitch that came before
- **The players:** each one's past miss rate on that pitch type

The notebook loads and combines TrackMan, Rapsodo and HitTrax data, builds pitch and player-profile features, and fits a logistic regression pipeline with spline transformations for selected continuous features. 

**Validation:** pitches from the same game are kept together. The train/test split and the five-fold cross-validation are both grouped by `GameUID`, which stops the model from seeing other pitches from the same game during training. The regularization strength `C` was tuned by grouped cross-validation on the training data only, and the notebook prints the held-out test scores after `C` is chosen.

**Metrics:** ROC-AUC (how well the model ranks misses above contact) and PR-AUC (how well it finds misses, which matters because misses are the smaller class). 

**Settings and seeds:** An experimental grouped-lasso feature selection used the `group-lasso` package, but it is not part of the final model.

**Dashboard page:** staff pick the hitter (her team, then her name), the pitcher (or "without" to see the hitter against anyone), and the pitch types to compare. The page shows a chart and a zone map, and either can be downloaded to print.

### 3. Ask the Data

1. A staff member asks a question in plain English.
2. A language model (Gemini 3.5 Flash-Lite on Google Vertex AI) picks from a fixed list of 23 calculations, such as a player profile, a comparison, a zone map or a series plan, and fills in the settings. It cannot write its own code or SQL.
3. Each calculation is a pandas function that computes the numbers from de-identified copies of the TrackMan, Rapsodo and HitTrax data in BigQuery.
4. The model writes the answer from those results, with sample sizes, and the page shows it with a table or graph.

Because every answer is calculated from the team's own data and shows its table, it gives the team's real numbers rather than general softball knowledge. Example questions:

- What are our biggest strengths and weaknesses?
- In which counts and pitch types is our hard contact worst?
- What is a specific opponent's pitch mix by count and batter handedness?

Players appear only as codes (a keyed hash of each name), so the language model and the logs never see a name. Names are swapped in on screen only after a staff member logs in. A weekly job rebuilds the de-identified tables every Monday and replaces the live tables only if row counts, columns, dates and codes all pass its checks. The app runs on Google Cloud Run behind a password.

---

## Results

### HitTrax pipeline

| | Before (manual uploads) | Now (automated pipeline) |
|---|---|---|
| Staff time per week | 1–2 hours downloading and uploading files | About 5 minutes requesting exports |
| New software | | None |
| Cost | | Pennies a year in cloud storage |

### Whiff prediction

| Model | Validation | ROC-AUC | PR-AUC |
|---|---|---:|---:|
| Logistic spline, C = 3 | Grouped five-fold cross-validation (training data) | 0.8689 | 0.5762 |

The cross-validation scores were shared during development and are not the held-out test score.

Example output: for one pitcher–hitter matchup across all pitch types, the model gave a **13.8%** chance that the hitter misses if she swings. (Players are not named here.)


### Ask the Data: running cost

| Item | Cost |
|---|---|
| Always-on hosting | $32 a month |
| Each question asked | About $0.005 (117 questions came to $0.58) |
| Weekly data refresh | $0.52 a month |
| **Total, from the billing statement** | **$35 a month** |

---

## Discussion

- **The pipeline removes a weekly chore.** HitTrax data now arrives without anyone remembering to upload it, which keeps the dashboard current with little staff time.
- **Matchups, not season averages.** Before, pitchers were compared only with other pitchers, using season averages, and there were no odds for a specific at-bat. The whiff model gives odds for any pitcher against any hitter, by pitch type.
- **Use it for prep, not in-game.** Devices stay out of the dugout, so the whiff page is built for pre-game work: which pitch to lean on, lineup and pinch-hit plans, bullpen matchups by series, and day-before scouting sheets.
- **Ask the Data is cheap to run.** Questions cost about half a cent each. Almost all of the monthly cost is the always-on hosting.

## Recommendations

For the coaching staff:

1. **Name one person to own the HitTrax schedule.**
2. **Check the "Data through" date** in the dashboard sidebar every week after Monday, when the weekly refresh runs (Mondays at 3 AM).
3. **Use the handover guide** for anything else.
4. **Treat whiff odds for hitters with few swings as rough.** Small samples give wider uncertainty.

## Limitations and next steps

What the data could not tell us:

- The model predicts a miss given a swing. It does not predict whether the hitter swings.
- Hitters with few recorded swings have higher uncertainty because of the small sample.
- "Ask the Data" can't answer questions about runners on base, score or wins, because the data doesn't record them, and it compares the team only with the other teams in the data.
- The numbers come from code, but the model writes the summary around them, so staff should check anything they act on.

With more time we would add:

1. **Rapsodo, delivered automatically,** using the same hands-free approach as HitTrax.
2. **A league-wide comparison,** using web scraping for team stats so the chat tool can show where the team stands against the whole league.
3. **Pitch suggestions, not just numbers:** which pitch to throw, where, and in which count, for every hitter the team faces.

---

## Data sources and tools

- **Data:** TrackMan, Rapsodo and HitTrax, provided by the partner
- **Analysis:** Python with pandas, NumPy, Matplotlib, scikit-learn and Jupyter (`group-lasso` for one experiment not in the final model)
- **Pipeline:** Gmail filters and a scheduled job that saves HitTrax files to Google Cloud
- **Hosting:** the dashboard and "Ask the Data" run on Google Cloud Run
- **Ask the Data:** Gemini 3.5 Flash-Lite on Google Vertex AI, Flask, pandas, BigQuery, Secret Manager and Chart.js
