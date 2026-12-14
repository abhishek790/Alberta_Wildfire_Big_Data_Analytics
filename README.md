# Alberta Wildfire Big Data Analytics

## Project overview

This Google Colab notebook analyzes Alberta historical wildfire records (2006–2025) and contains two separate experiments:

1. **Big Data processing benchmark:** compares Pandas and Apache Spark (PySpark) execution time for equivalent CSV processing and yearly aggregation tasks.
2. **Machine learning comparison:** compares Logistic Regression and Random Forest for classifying whether a wildfire is a large fire.

The two experiments are kept separate. Spark is used only in the processing benchmark. The machine-learning models use scikit-learn.

## Dataset

The notebook is designed for:

`fp-historical-wildfire-data-2006-2025.csv`

The supplied dataset contains approximately 27,828 rows and 50 columns, covering 2006–2025. The notebook checks the actual dimensions and fields when it runs.

Upload the CSV when prompted by the notebook. Alternatively, edit the upload cell to point to a copy stored in Google Drive.

## Open and run in Google Colab

1. Download `Alberta_Wildfire_Big_Data_Analytics_Colab.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the `.ipynb` file.
4. Run the notebook cells from top to bottom.
5. When prompted, upload `fp-historical-wildfire-data-2006-2025.csv`.
6. Allow the PySpark installation and Spark startup cells to finish.

A Colab runtime with sufficient memory for the CSV and installed packages is recommended. The notebook installs PySpark itself; other core analysis libraries are imported in the notebook.

## Experiment A: Pandas vs Apache Spark

### Objective

Measure how execution time changes as the amount of input data increases, and compare the time required by Pandas and Spark to perform the same processing task.

### Workload sizes

The notebook benchmarks 25%, 50%, 75%, and 100% of the input dataset.

### Operations

Both frameworks perform equivalent operations:

- Read the CSV workload.
- Convert `CURRENT_SIZE` to a numeric value.
- Exclude records with missing `YEAR` or `CURRENT_SIZE`.
- Group records by `YEAR`.
- Calculate fire count, average fire size, and maximum fire size.

Each workload is run three times after a warm-up. The notebook reports the median execution time and plots the comparison. Spark's lazy computation is forced with `collect()` so the measured time includes execution of the aggregation. Spark session startup is excluded from the timed operation.

**Benchmark environment note:** Spark runs in local mode on the single Colab machine. This is not a multi-node cluster benchmark. Spark overhead can make it slower than Pandas on a relatively small dataset.

## Experiment B: Logistic Regression vs Random Forest

### Objective

Compare two scikit-learn classification models on the same wildfire prediction task.

### Target

The target is derived from `CURRENT_SIZE`:

- `1` = large fire (at or above the 95th percentile of recorded fire size)
- `0` = not-large fire

The notebook calculates and prints the threshold in hectares when executed. This percentile-based threshold is an exploratory project definition, not an official Alberta operational definition.

### Train/test split

The notebook uses a chronological split:

- Training: years up to and including 2021
- Testing: years 2022–2025

Both models use the same feature set, preprocessing pipeline, and split.

### Models

- **Logistic Regression:** baseline linear classifier.
- **Random Forest:** tree-based classifier that can represent nonlinear patterns and interactions.

Preprocessing is performed using scikit-learn pipelines. Numeric features are imputed and scaled; categorical features are imputed and one-hot encoded. The preprocessing is fitted on the training data as part of each model pipeline.

### Evaluation

The notebook reports:

- Accuracy
- Precision for the large-fire class
- Recall for the large-fire class
- F1-score for the large-fire class
- Balanced accuracy
- ROC-AUC
- Classification reports
- Confusion matrices
- ROC and precision-recall curves

It also displays Random Forest feature importance for the transformed features.

For a project focused on identifying large fires, interpret precision, recall, and F1 for the large-fire class. Do not select a model using accuracy alone.

## Notebook sections

1. Install and import libraries
2. Upload the wildfire CSV
3. Load and inspect the dataset
4. Exploratory data analysis
5. Experiment A — Pandas vs Apache Spark benchmark
6. Experiment B — Logistic Regression vs Random Forest
7. Model evaluation and visualizations
8. Random Forest feature importance
9. Results interpretation and reproducibility notes

## Important limitations

- **Predictor timing:** Verify each candidate weather and fire-characteristic field against the official dataset data dictionary. A field recorded after a fire starts or grows may cause information leakage and should not be used in an early-warning model.
- **Historical classification only:** The model is a research experiment using historical records, not an operational wildfire forecast or evacuation tool.
- **Threshold choice:** The 95th-percentile target threshold is data-derived. Report the actual threshold printed by the notebook and explain this choice in the project report.
- **Single-machine benchmark:** Colab local-mode Spark results do not demonstrate performance on a distributed cluster.
- **Runtime variability:** Colab hardware and execution conditions can vary. Record runtime type, CPU/RAM, software versions, and execution date when reporting benchmark results.
- **Benchmark scope:** The benchmark measures elapsed time for the specified read/filter/group/aggregate workload. It does not by itself measure peak memory or multi-node scalability.

## Reproducibility

The notebook uses a fixed random seed (`42`) for the machine-learning models. It prints key software versions and the Spark version near the end. Save the notebook outputs after a successful run so the measured benchmark times, target threshold, and model metrics are preserved.

## Technologies

- Python
- Google Colab
- Pandas
- Apache Spark / PySpark
- scikit-learn
- Matplotlib
- Seaborn

