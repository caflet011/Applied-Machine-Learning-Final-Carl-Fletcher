# Applied-Machine-Learning-Final-Carl-Fletcher
Applied Machine Learning Final Carl Fletcher
How to run in the repository (v2.0 - fully AI generated)

Put the flight CSV or ZIP and the weather_2024 folder in the project directory. If the flight file is elsewhere, set FLIGHT_FILE in the next cell to its path. A file picker is also available if the notebook is running on a desktop.
Use Python 3.10+ with Jupyter, NumPy, pandas, scikit-learn and Matplotlib installed (for example, python -m pip install jupyter numpy pandas scikit-learn matplotlib). The environment cell records actual versions. Allow sufficient memory for seven million rows and a 20-column float matrix. The development search uses at most 300,000 training rows per fold for computational feasibility.
From the repository's project directory, open this notebook, restart the kernel, and run all cells. Use the saved weather cache to avoid API rate limits. If the cache is incomplete, the download cell resumes missing airports. A daily API limit requires resuming after the limit resets.
Compare the core results to the saved outputs and review all new audit and diagnostic outputs. The expected cohort is 7,079,081 flights, 53,605 Code B cases and 348 airports; the expected feature shape is (7,079,081, 20). The saved Random Forest threshold is 0.093850 and precision/recall are approximately 0.11348/0.15379. Differences in input, archive revisions or library versions may change results.
Include this executed notebook, the matching README/dependencies, airport snapshot, cache and authorized data-access instructions in the final repository. The instructor must have access to the submitted repository and the exact original data. The notebook alone cannot verify repository permissions.
Source	File or acquisition procedure	Role
Kaggle 2024 US flight dataset	Original full-year flight_data_2024.csv or ZIP containing that CSV, supplied with the project/data instructions	7,079,081 scheduled flight rows and outcome codes
OpenFlights airport database	Airport table from the URL, with the three explicit coordinate/time-zone fixes below	IATA codes, latitude/longitude and time zone
Open-Meteo historical archive	Jan 2024 through Dec 2024 with padding from 2023-12-31 to 2025-01-02, hourly UTC values for each airport; weather_2024/<IATA>.json	Observed/reconstructed historical weather
