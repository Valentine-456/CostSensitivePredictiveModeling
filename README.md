# Project 2 — Cost-Sensitive Predictive Modeling

**Course:** Advanced Machine Learning, Warsaw University of Technology  
**Objective:** The objective is to develop a high-performance, cost-effective predictive model to identify customers most likely to convert on a marketing offer. The challenge requires striking a delicate balance: maximizing revenue while strictly managing the costs associated with data acquisition and negative customer impact.

**Scoring summary:** The model should select up to 1,000 customers from the test set who are most likely to accept the offer, while also reporting which input variables were used. The financial score rewards correct targeting with **+EUR 10** for each true positive and penalizes wasted targeting with **-EUR 5** for each false positive. Model complexity is also penalized with **-EUR 200** for every variable used, so a smaller set of strong predictors can outperform a larger but only slightly more accurate model. The final score is calculated as `Score = (TP * 10) - (FP * 5) - (NoVariables * 200)`, and leaderboard ranking determines the model-performance part of the project grade.



---
## 1. Clone the Repository

```bash
git clone https://github.com/Valentine-456/CostSensitivePredictiveModeling.git
cd ./CostSensitivePredictiveModeling
````

## 2. Create Python Virtual Environment

Python 3.10 is recommended.

### Mac / Linux

```bash
python -m venv .venv
source .venv/bin/activate
```

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```


## 3. Install Dependencies

```bash
pip install -r requirements.txt
```
