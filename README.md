# Early Sepsis Detection

Hourly prediction of sepsis for 40,336 intensive-care patients, using data from the [PhysioNet/CinC Challenge 2019](https://physionet.org/content/challenge-2019/1.0.0/).

**Task.** Each row is one hour of one patient's stay: vital signs, lab results and admission data. At every hour, the model estimates the risk of sepsis using only what is already known at that hour. The label switches to 1 six hours before the clinical onset of sepsis, so the early warning is built into the target. Only 1.8% of the hours are positive.

## Results

XGBoost on 8,068 test patients never seen in training. Only the features change from one row to the next.

| Features | Count | AUC (95% CI) | Average precision | Utility |
|---|---|---|---|---|
| First version: 5 vital signs | 75 | 0.692 (0.671–0.710) | 0.042 | 0.137 |
| + temperature, diastolic pressure, last known values | 113 | 0.725 (0.709–0.742) | 0.053 | 0.190 |
| + lab values | 140 | 0.797 (0.781–0.811) | 0.074 | 0.314 |
| + time since last test, number of tests | 194 | 0.832 (0.816–0.846) | 0.100 | 0.398 |
| **+ age, sex, admission data** | **199** | **0.839 (0.824–0.853)** | **0.104** | **0.404** |

Confidence intervals come from a bootstrap over patients. Utility is the challenge's own metric: 0 means never raising an alert, 1 is a perfect model. It is not comparable to the official ranking, which used a hidden test set and a third hospital.

At the threshold chosen on the validation set, 79% of septic patients are flagged in the 12 hours before onset, and 33% of non-septic patients get at least one false alert.

## Approach

### 1. No look-ahead

- **Causal features only.** Rolling statistics over 6, 12 and 24 hours, last known values, time since the last measurement and number of measurements so far.
- **Automated test.** 300 patient records are cut at a random hour and every feature is recomputed without the rest of the stay. The values must not change.
- **Why it matters.** Backward filling of lab values gave at least one future value to 76% of those patients.

### 2. Honest validation

- **Split by patient**, stratified by hospital and outcome: 60% train, 20% validation, 20% test.
- The number of trees and the alert threshold are chosen on the validation set, never on the test set.

### 3. What each mistake would have been worth

| Shortcut | AUC with it | AUC without it |
|---|---|---|
| Random split by row instead of by patient | 0.934 | 0.839 |
| Backward fill of lab values (lab model without test timing) | 0.823 | 0.809 |

## What I learned

- **Features matter more than the model.** Logistic regression on the full feature set (0.753) beats XGBoost on the first feature set (0.692). With the same features and 200,000 training hours: logistic regression 0.753, random forest 0.816, XGBoost 0.827.
- **When a test is ordered is as telling as its result.** Shuffling the timing and number of lab tests costs 0.147 of AUC, against 0.068 for all vital signs. Clinicians order more tests when they are worried, so the model partly learns their behaviour.
- **The model does not travel well.** Performance drops when it is trained in one hospital and tested in the other:

| Trained on | Tested on A | Tested on B |
|---|---|---|
| Hospital A | 0.820 | 0.764 |
| Hospital B | 0.741 | 0.858 |

## Limitations

- Retrospective public data, with no clinical validation. This is not a medical device.
- The sepsis label depends partly on treatment decisions, such as antibiotics and blood cultures.
- The test patients come from the same two hospitals as the training patients, so 0.84 should not be expected in a new hospital.

## Run it

1. Download the data as a single CSV from [Kaggle](https://www.kaggle.com/datasets/salikhussaini49/prediction-of-sepsis) and save it as `Dataset.csv` in this folder.
2. Install the packages: `pip install -r requirements.txt`
3. Open and run `sepsis_early_detection.ipynb`. The notebook's text is in French.

## Data

Reyna MA, Josef CS, Jeter R, et al. *Early Prediction of Sepsis From Clinical Data: The PhysioNet/Computing in Cardiology Challenge 2019.* Critical Care Medicine 48(2):210–217, 2020. Data released under CC BY 4.0.
