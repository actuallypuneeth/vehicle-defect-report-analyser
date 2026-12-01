Vehicle Defect Report Analyser

Status: in progress (started November 2026)

Drivers report vehicle problems to safety regulators, and those reports are public. This project turns thousands of raw complaint records into a clear picture of which components fail most, how that changes over time, and which complaints sound serious. It also tests whether a simple model can work out the faulty component just from the complaint text.

The data comes from the US National Highway Traffic Safety Administration (NHTSA) public complaints database.

How it will work:
1. Get the data: download complaint records for one model year.
2. Clean it: fix dates and keep the component, the complaint text and the crash / fire / injury flags.
3. Store it: load it into a small SQLite database and answer questions with SQL queries.
4. Find patterns: count complaints by component per month and chart the trends.
5. Classify complaints: train a model (scikit-learn) to guess the component from the complaint text, and check how often it agrees with the official label.
6. Learn from mistakes: look at the cases the model gets wrong and explain why.

Plan:
[x] Set up the repo and plan
[ ] Steps 1–2: download and clean one model year of complaints
[ ] Step 3: SQLite database and first queries
[ ] Step 4: charts of the most-reported components and trends
[ ] Steps 5–6: text classifier and error analysis
[ ] Write-up of findings

Tools:
Python, pandas, SQLite, Matplotlib, scikit-learn.
