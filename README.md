# MESSAGE-INTELLIGENCE-SYSTEM-SUPERVISED-LEARNING-PR4.

# Message Intelligence System

A supervised learning project that classifies messages as **Legitimate (0)** or **Spam (1)**. It compares KNN, SVM, and Gaussian Naive Bayes models using the supplied message dataset.

## Project files

| File | Purpose |
|---|---|
| `Message_Intelligence_Project_Notebook.ipynb` | Assignment notebook arranged in PDF Parts A–G. Each question is followed by an easy explanation and its code cell. |
| `message_intelligence.py` | Complete analysis script: data preparation, model training, evaluation, KNN experiments, Bayes example, and plots. |
| `app.py` | Streamlit dashboard for viewing metrics and trying predictions. |
| `requirements.txt` | Python packages needed for the notebook, analysis script, and app. |
| `solutions_by_part/` | Written answers grouped to match the assignment parts. |
| `STREAMLIT_GUIDE.md` | Step-by-step instructions for starting and using the app on Windows. |

Keep the supplied CSV in the same folder as `app.py` and `message_intelligence.py`, or upload it in the app sidebar. The expected file is named `Message_Intelligence_Dataset_5200 - Message_Intelligence_Dataset_5200.csv.csv`.

## Dataset and features

The target column is `spam_label`: 0 means legitimate and 1 means spam. The models use 12 numeric columns describing message length, words, URLs, digits, special characters, keyword scores, sender activity/account age, message volume, and time.

The project excludes `message_id`, raw `message_text`, and `timestamp` from model training. The Streamlit prediction form therefore asks for numeric feature values; it does not classify free-form text directly.

The dataset contains 5,200 rows: 4,227 legitimate messages and 973 spam messages. The analysis uses a stratified 80/20 train/test split with random state 42. Missing feature values are filled with the median inside each model pipeline.

## Setup on Windows

1. Put the project files and CSV in one folder.
2. Open PowerShell in that folder.
3. Install the required packages:

   `py -m pip install -r requirements.txt`

If Windows does not recognize `py`, use `python` in its place.

## Run the project

### Assignment notebook

Start Jupyter with `py -m jupyter notebook`, open `Message_Intelligence_Project_Notebook.ipynb`, then run cells from top to bottom. The notebook follows Parts A–G and Questions 1–24.

### Analysis script

Run `py message_intelligence.py`. If the CSV is in another location, provide its path with `py message_intelligence.py --data "path/to/file.csv"`.

The script prints model metrics, classification reports, KNN comparisons, a manual Bayes calculation, and examples of misclassified records. It saves:

- `model_metrics.csv`
- `model_comparison.png`
- `confusion_matrix.png`

### Streamlit app

Run `py -m streamlit run app.py`. Open the local address printed in PowerShell, usually `http://localhost:8501`. Keep PowerShell open while using the app.

The app displays dataset counts and held-out metrics. Choose a classifier, enter numeric feature values, and click **Classify** to see a prediction and estimated spam probability. See `STREAMLIT_GUIDE.md` for detailed steps and troubleshooting.

## Understanding the evaluation

- **Accuracy**: share of all predictions that are correct.
- **Precision**: among messages predicted as spam, the share that are actually spam.
- **Recall**: among all actual spam messages, the share detected by the model.
- **F1 score**: balance between precision and recall.
- **Confusion matrix**: counts of correct and incorrect predictions for both classes.

Because the dataset has more legitimate messages than spam, compare precision, recall, and F1 alongside accuracy. Use the measured results from your own run in the final report.

## Assignment submission checklist

- Run the notebook and include its results.
- Add labels and a short interpretation under each chart.
- Capture screenshots of the notebook and working app.
- Prepare the theory definitions PDF and a descriptive repository page.
- Follow the assignment instructions for the GitHub repository, live app URL, and 5–10 minute face-and-screen video.

## Source code

The complete source code is kept in the separate Python files and the question-wise notebook cells. This README explains how to use those files without duplicating their full code.

**##AUTHOR**
**PATHAN SAHIL**
