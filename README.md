# Applied-Machine-Learning-Final-Carl-Fletcher (README is AI Generated)
Author: Carl Fletcher
Project: Predicting weather-related flight cancellations in the United States
Repository version: 2.0 (AI-assisted reproducibility documentation)
Data period: January–December 2024
1. Project overview
This project investigates whether historical airport weather can distinguish scheduled flights canceled for a weather-related reason from other scheduled flights. Earlier milestones studied all cancellations using Logistic Regression, Isolation Forest and other models. Because weather cannot directly explain many operational cancellations, the final project narrows the outcome to flights with the recorded cancellation reason Code B.

One observation represents one scheduled flight. The binary target is 1 when a flight is canceled and its cancellation code is B, and 0 otherwise (including flights that operated and flights canceled for other reasons). Code B indicates the reported weather reason, not a verified extreme-weather severity threshold. The final analysis compares Random Forest, Logistic Regression and a constant-prevalence/no-alert baseline on the same cohort.
2. Repository contents
Applied-Machine-Learning-Final-Carl-Fletcher/
├── README.md
├── requirements.txt
├── .gitignore
├── Fletcher_Final_Project_Executed.ipynb
├── Carl Fletcher Final Project for Machine Learning (2).ipynb
└── data_inputs/
    ├── 2024.npz
    ├── 2024.json
    └── weather_code_b_2024.xz
- Fletcher_Final_Project_Executed.ipynb: recommended entry point. The notebook has saved outputs from the archived-data rerun and can refit the models with the included frozen snapshots.
- Carl Fletcher Final Project for Machine Learning (2).ipynb: original final workbook with raw CSV ingestion, airport mapping, weather download and matching code, original results, visualization, and milestone feedback. Preserved as supplied, including cells with saved outputs and cells not executed in that version.
- data_inputs/ contains the original preserved 2024 schedule snapshot, its provenance manifest and the compressed 20-feature weather matrix with the Code B label and month vector. They are not substitutes for the complete raw CSV or original hourly weather cache.
- requirements.txt: numerical package versions from the executed rerun, together with the Jupyter and IPython dependencies.
3. Quick start — run the included archived-data notebook
1. Download or clone the repository and open a terminal in its root (the directory containing this README).
2. Use Python 3.12 where possible; the recorded rerun used Python 3.12.16. The executed notebook uses hashlib.file_digest (Python 3.11+), and the pinned package versions also have their own Python requirements. A 64-bit Python environment is recommended.
   python -m venv .venv
3. Activate the environment and install dependencies.
   Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   macOS/Linux:
   source .venv/bin/activate
   python -m pip install -r requirements.txt
4. Make sure all three supplied files remain in data_inputs/. No Kaggle download, file picker or weather API requests are needed for this path.
   jupyter notebook Fletcher_Final_Project_Executed.ipynb
5. Select the correct Python kernel, restart it, and run all cells. Allow sufficient memory and processing time for approximately seven million flights and two models; the weather feature matrix alone is about 566 MB in float32 form, and preprocessing and fitting create additional arrays. The 120-tree forest uses a maximum of 150,000 sampled training rows per tree and four worker jobs.
6. Check the input manifest, cohort counts, split, metrics and plots against the saved outputs. Numerical differences across environments may change the fitted models and validation-selected thresholds.
4. Data sources and provenance
Source	Acquisition / artifact	Role
Kaggle Flight Delay Dataset 2024, version 2	Original flight_data_2024.csv or an archive containing the CSV; preserved schedule subset in data_inputs/2024.npz	2024 scheduled flight records, schedule identifiers, dates and outcomes
OpenFlights airport database	Airport lookup used by the original notebook; three explicit airport corrections in the source code	IATA code, latitude, longitude and time zone
Open-Meteo historical archive	Hourly UTC data for the original weather matching process, 2023-12-31 through 2025-01-02 inclusive; frozen weather features in data_inputs/weather_code_b_2024.xz	Origin/destination historical weather at scheduled departure and estimated arrival
The schedule and manifest were extracted unchanged from Fletcher_Final_Repository.zip (members data/2024.npz and data/2024.json). The weather snapshot was extracted unchanged from Fletcher_Final_Project_GitLab.zip (member final_project/data/weather_code_b_2024.xz). The executed notebook verifies the weather snapshot checksum, original source hash recorded in the schedule manifest, row counts, dates, label compatibility and other data integrity checks. Weather data are attributed to Open-Meteo; the weather archive is historical, not information demonstrably available before a flight.

See the recorded source version and hashes in data_inputs/2024.json and the executed notebook's input manifest. The package does not include the original full raw CSV, a complete per-airport JSON cache, or the original standalone OpenFlights airport snapshot. Provide the instructor access to the exact original Kaggle version and any separately retained cache and airport snapshot, subject to the sources' access and redistribution terms.
5. Optional — rebuild weather features from the original data
The original workbook documents the raw-data acquisition route:
1. Obtain the exact Kaggle version-2 flight CSV or ZIP and place it in the project root. Name it flight_data_2024.csv or flight_data_2024.zip, or set the FLIGHT_FILE environment variable to its path.
2. If available, place the original weather_2024/ directory next to the notebook, with one <IATA>.json per airport. The workbook loads the OpenFlights airport lookup from its URL and corrects XWA, BIH and EAR. Preserve the matching airport table externally for exact reproducibility.
3. Open the original workbook in Jupyter. The first input cell accepts the environment variable, default local path or a desktop picker. A legacy second input cell also launches a desktop picker: select the same source file again, or skip that duplicate picker cell (the subsequent loading cell uses the already set file variable). On a headless server, avoid running the legacy Tkinter picker.
4. Run the notebook's subsequent loading, audit, airport mapping, download, UTC conversion, weather matching, model and diagnostic cells in order. The weather-download cell fetches missing airports in batches, writes the hourly JSON cache and retries applicable rate limits. If the daily API limit is reached, resume after it resets. Internet access is required for the live lookup and any missing weather.
5. Compare cohort, features and model metrics to the original saved outputs below. Source revisions and library versions may affect them. The archived-data notebook is the primary reproducible path for this package; a complete raw-data rebuild is not verified here.
6. Analytical workflow
1. Read and validate the scheduled flight population; audit duplicates, identifiers, missingness and labels.
2. In the original workflow, match each origin and destination to an airport and its time zone, convert scheduled times to UTC, and align to hourly weather.
3. Construct 20 retrospective predictors: eight weather measurements (temperature, humidity, precipitation, snowfall, wind speed, wind gust, cloud cover, surface pressure) plus six-hour precipitation sum and maximum gust at each endpoint.
4. Split flights chronologically; compute median imputation and standardization on training rows only, then apply to later periods.
5. Fit the Random Forest (120 trees, maximum 150,000 samples per tree, minimum leaf size 10, random seed 42) and Logistic Regression (L2 penalty, C=1, lbfgs, maximum 500 iterations).
6. Choose the alert threshold by maximum F1 on September–October and evaluate each fixed model on November–December. Evaluate precision, recall, F1, average precision, ROC AUC, MCC, accuracy and confusion matrices, rather than relying on accuracy alone.
7. Analyze class distribution, airline representation, errors and practical review-budget tradeoffs. The original raw workbook contains the original A/B/C/D analysis; the archived rerun uses prior saved A/C/D aggregate counts because the individual non-B cancellation codes are not preserved.
Dataset and chronological validation
Period	Purpose	Flights	Code B	Prevalence
Jan–Aug	Training	4,714,977	40,909	0.868%
Sep–Oct	Threshold selection	1,198,119	7,546	0.630%
Nov–Dec	Retrospective evaluation	1,165,985	5,150	0.442%
Full year	Total	7,079,081	53,605	0.757%
The archived dataset contains 348 airports, 96,315 total recorded cancellations and a weather feature matrix of shape (7,079,081, 20). One row has missing weather values. The model retains all flight rows and uses training medians to fill missing values. November–December is held out from fitting and threshold choice in this run, but was examined in earlier project iterations; it is not a newly untouched holdout.
7. Results and interpretation
Executed archived-data rerun (November–December 2024):
Model	Precision	Recall	Average precision	True positives	False positives
Constant prevalence / no alerts	0.00%	0.00%	0.44%	0	0
Random Forest	12.09%	14.85%	4.91%	765	5,565
Logistic Regression	5.80%	21.61%	3.70%	1,113	18,067
The Random Forest threshold was approximately 0.098385. It had higher precision and average precision than Logistic Regression, while Logistic Regression identified more Code B cases at its own F1-selected threshold. The low positive prevalence and substantial false-alert and missed-case burden make these findings exploratory, not a deployment recommendation.

Original workbook saved Random Forest output (distinct run): threshold 0.093850; precision 0.11348 (11.35%); recall 0.15379 (15.38%); average precision 0.04916 (4.916%). These values are the original reference, not the exact rerun metrics. The discrepancy is not independently attributed to a particular cause.
8. Limitations and future work
- The final comparison is retrospective: observed/reconstructed weather at departure and estimated arrival is not equivalent to a forecast issued before a two-hour operational decision cutoff.
- Severe class imbalance makes accuracy alone misleading. A fresh prospective evaluation with forecast issue timestamps and contemporaneous flight status is needed to substantiate operational performance.
- The fixed-model comparisons and time-based threshold selection are executed. A true expanding-window hyperparameter search remains future work in the packaged rerun; the raw workbook's general development-search description should not be interpreted as a completed rerun.
- The archived snapshots preserve the available schedule identifiers and feature/target values, not every raw flight field or per-airport weather observation. The raw join and full duplicate audit cannot be independently reconstructed from the package.
- Exact original data access and instructor repository permissions must be checked before submission.
9. Academic and AI-use statement
This is Carl Fletcher's Applied Machine Learning final project, developed through successive milestones and feedback. ChatGPT supported code generation, analytical comparison, execution of the archived-data version, formatting and this README; Claude was used to review the original AI-use statement. The notebooks contain the detailed AI-use statements and feedback response log. The student is responsible for interpreting the results, verifying the data and providing an accessible, authorized final repository.
