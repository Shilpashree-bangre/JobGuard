# JobGuard: Helping Job Seekers Spot Employment Scams

JobGuard checks whether a job posting or an unsolicited recruiter message is likely a scam. It combines two techniques:

1. **Supervised text classification:** TF-IDF features + logistic regression, trained on the EMSCAD dataset. It returns `fraudulent` / `legitimate` with a probability.
2. **Rule-based reasoning:** ordered IF/THEN rules based on FTC job-scam guidance (payment requests, sensitive information before an interview, unsolicited chat-only contact). The rules run first and can override the model. Low-confidence predictions and missing information go to **review**.

The output is a documented recommendation (**likely legitimate**, **suspicious** or **review**) with the rule and source that produced it. It is a classroom prototype: it does not block messages or guarantee that an offer is safe.

## Results (EMSCAD test set, fraud class)

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Always predict "legitimate" (baseline) | 0.955 | 0.000 | 0.000 | 0.000 |
| TF-IDF + logistic regression | 0.987 | 0.952 | 0.738 | **0.832** |

* 15,866 postings after removing duplicates (about 4.5% fraudulent), with a stratified 70/15/15 train/dev/test split.
* `C`, the decision threshold (0.55) and the low-confidence band (±0.15) were tuned on the dev set only. The test set was used once.
* Test confusion matrix: 79 scams caught, 28 missed, 4 false alarms.
* The baseline gets about 95% accuracy while catching no scams, which is why results are reported on the fraud class.

## Repository contents

| File | What it is |
|---|---|
| `JobGuard_Classifier.ipynb` | Data cleaning, split, baseline, training, tuning, final test, top features, error analysis, scoring of reserved recruiter messages, missed scams by source |
| `JobGuard_Rules.xlsx` | Ordered rules with sources, rule tests and the combined system applied to recruiter messages |
| `requirements.txt` | Python packages |

## How to run

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `JobGuard_Classifier.ipynb` in VS Code or Jupyter and run all cells. The notebook uses `fake_job_postings.csv` if it is in the folder, and otherwise downloads a public copy.

## Data and sources

* Vidros, S., Kolias, C., Kambourakis, G., & Akoglu, L. (2017). Automatic detection of online recruitment frauds: Characteristics, methods, and a public dataset. *Future Internet, 9*(1), 6. (EMSCAD; also on Kaggle as "Real or Fake Job Posting Prediction".)
* Federal Trade Commission. *Job Scams.* consumer.ftc.gov/articles/job-scams (accessed December 8, 2026).

## Limitations

* EMSCAD contains 2012–2014 job postings, not recruiter messages. The reserved messages test whether the model transfers.
* The model learns wording, not intent, so a scam that copies a real company's style can look legitimate. The rules address this.
* Non-English, image-only and attachment-based messages are sent to review.

*AAI 6600 Final Project, Shilpashree Vinayaka Bangre*
