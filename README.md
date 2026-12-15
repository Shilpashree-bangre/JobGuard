# JobGuard: Helping Job Seekers Spot Employment Scams

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Shilpashree-bangre/JobGuard/blob/main/JobGuard_Classifier.ipynb)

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
* Results produced in Google Colab with scikit-learn 1.6.1. Other versions can pick a slightly different threshold, because several thresholds score almost the same F1 on the dev set.
* `C`, the decision threshold (0.55) and the low-confidence band (±0.15) were tuned on the dev set only. The test set was used once.
* Test confusion matrix: 79 scams caught, 28 missed, 4 false alarms.
* The baseline gets about 95% accuracy while catching no scams, which is why results are reported on the fraud class.

## Missed scams: job postings vs. recruiter messages

The classifier was trained on job postings, so it was also tested on 8 real recruiter messages I received (anonymized; expected labels written before testing): 6 scams and 2 genuine messages.

| Source | Scams | Missed by classifier | Missed by full JobGuard (classifier + rules) |
|---|---|---|---|
| Job postings (EMSCAD test set) | 107 | 28 (26.2%) | n/a: postings have no answers to the rule questions |
| Real recruiter messages | 6 | 6 (100%) | 0 |

All 6 message scams scored below 0.27, under the 0.55 threshold. The rules caught all of them: five unsolicited text or WhatsApp offers through R4, and one email asking for a $600 training fee plus a driver's license, EAD and visa through R2 (model probability 0.010). Both genuine messages were rated likely legitimate. With only 8 messages this is a small sample, but it shows that a model trained on 2012–2014 job ads does not transfer to modern recruiter text scams.

## Repository contents

| File | What it is |
|---|---|
| `JobGuard_Classifier.ipynb` | Data cleaning, split, baseline, training, tuning, final test, top features, error analysis, scoring of reserved recruiter messages, missed scams by source |
| `JobGuard_Rules.xlsx` | Ordered rules with sources, 8 rule tests, the combined system on 8 real recruiter messages, and missed scams by source |
| `requirements.txt` | Python packages |

## How to run

**Easiest (no setup):** click **Open in Colab** at the top of this page, then **Runtime → Run all** (click **Run anyway** if Colab shows a warning). The notebook downloads the dataset automatically and takes about 3 minutes.

**Locally:**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `JobGuard_Classifier.ipynb` in Jupyter or VS Code and run all cells.

**Rules:** open `JobGuard_Rules.xlsx`. Copy a message's `ml_label` and `p_fraud` from Section 8 of the notebook into the **Messages** sheet and answer the yes/no questions; the result, the rule that fired and its source fill in automatically.

## Data and sources

* Vidros, S., Kolias, C., Kambourakis, G., & Akoglu, L. (2017). Automatic detection of online recruitment frauds: Characteristics, methods, and a public dataset. *Future Internet, 9*(1), 6. (EMSCAD; also on Kaggle as "Real or Fake Job Posting Prediction".)
* Federal Trade Commission. *Job Scams.* consumer.ftc.gov/articles/job-scams (accessed December 8, 2026).

## Limitations

* EMSCAD contains 2012–2014 job postings, not recruiter messages. The reserved messages test whether the model transfers.
* The model learns wording, not intent, so a scam that copies a real company's style can look legitimate. The rules address this.
* Non-English, image-only and attachment-based messages are sent to review.

*AAI 6600 Final Project, Shilpashree Vinayaka Bangre*
