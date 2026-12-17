# Hospital Capacity Digital Twin
### A Validated and Stress-Tested Hospital Decision-Support Platform

**Healthcare Analytics Capstone | November 2026**

An integrated hospital decision-support prototype combining readmission risk prediction, digital-twin hospital bed-capacity simulation, and a locally hosted LLM-powered Text-to-SQL assistant.

The platform uses synthetic EHR data from Synthea and a real, de-identified open dataset from UCI. It integrates predictive modelling, uncertainty estimation, operational simulation, SQL safety guardrails, and an interactive Streamlit dashboard.

**Project Status: Completed**

## Project Overview

Hospital managers must balance limited bed capacity against potentially avoidable 30-day readmissions. This project explores three connected capabilities:

1. Predicting readmission risk using machine learning and evaluating model reliability.
2. Simulating hospital bed capacity and comparing risk-based discharge-support policies.
3. Allowing users to query hospital data using natural language through a locally hosted LLM assistant.

The platform consists of three integrated components:

| Component | Description | Status |
|---|---|---|
| Part A – Readmission Prediction | Data engineering, cohort construction, risk modelling, calibration, uncertainty and explainability | Completed |
| Part B – Digital Twin | SimPy-based hospital bed simulation, validation, policy experiments and sensitivity analysis | Completed |
| Part C – Text-to-SQL Assistant | Local LLM integration, semantic layer, SQL guardrails, benchmark evaluation and dashboard integration | Completed |

## Datasets

The datasets and generated database are not stored in this repository.

### 1. Synthea Synthetic Patient Data

- Synthetic patient records generated locally using Synthea.
- JDK 17 used for generation.
- Generation command:

```bash
run_synthea.bat -p 5000 -s 42 Massachusetts --exporter.csv.export=true
```

- 5,000 patients were requested; 5,712 patients were generated across 18 relational tables.
- Used for cohort construction, simulation, the Text-to-SQL assistant and initial modelling.

Copy the generated CSV files into:

```text
data/raw/synthea/
```

### 2. UCI Diabetes 130-US Hospitals

- Real, de-identified inpatient encounter data from 1999–2008.
- Original dataset: 101,766 encounters from 71,518 patients.
- After excluding 2,423 encounters associated with death or hospice discharge, 99,343 encounters from 69,990 patients remained.
- Used for external evaluation of readmission prediction models.
- License: CC BY 4.0.

Dataset: [UCI Machine Learning Repository – Diabetes 130-US Hospitals](https://archive.ics.uci.edu/dataset/296)

Place `diabetic_data.csv` and `IDS_mapping.csv` in:

```text
data/raw/uci/
```

## Installation and Setup

Install the project dependencies from the project root:

```bash
pip install -r requirements.txt
```

The project uses Python, DuckDB, Scikit-learn, XGBoost, SimPy, SQLGlot, Streamlit and locally hosted Qwen language models.

## Reproducing Part A – Data and Readmission Prediction

Run the following scripts from the project root in the specified order:

```bash
python scripts/load_db.py
python scripts/eda.py
python scripts/model_synthea.py
python scripts/cv_synthea.py
python scripts/cv_uci.py
python scripts/calibrate_conformal_uci.py
python scripts/risk_scores_synthea.py
python scripts/topk_uci.py
python scripts/age_risk_check.py
python scripts/temporal_synthea.py
```

- `load_db.py` creates the DuckDB database `hospital.duckdb`.
- `eda.py` creates the cleaned analytical tables `syn_stays` and `uci_clean`.
- Subsequent scripts perform modelling, validation, calibration, risk-score generation and analysis.
- Outputs are written to `reports/tables/` and `reports/figures/`.

### Part A – Methodology

- Defined 30-day readmission as a new inpatient admission beginning 0–30 days after discharge.
- Constructed and cleaned the Synthea and UCI cohorts.
- Developed Logistic Regression and XGBoost readmission prediction models.
- Compared model performance against an approximated LACE index.
- Used patient-grouped cross-validation to reduce patient-level data leakage.
- Evaluated calibration and class-conditional conformal prediction.
- Conducted subgroup analysis across age, sex and race.
- Used SHAP to examine model feature contributions.
- Generated out-of-fold Synthea risk scores for the digital-twin simulation.

### Part A – Key Results

UCI Diabetes dataset, 5-fold patient-grouped cross-validation:

| Model | AUROC |
|---|---:|
| XGBoost | 0.673 |
| Logistic Regression | 0.661 |
| Approximated LACE | 0.561 |

Additional findings:

- The top 10% of patients ranked by XGBoost risk contained 23.0% of readmissions on UCI data (lift 2.31).
- Class-conditional conformal prediction achieved 89.6% coverage for readmitted patients and 90.7% for non-readmitted patients at a 90% target.
- 66.2% of patients received an uncertain two-label prediction set, reflecting the model's modest discrimination.

Synthea readmissions are partly driven by the generator's rules. Therefore, Synthea results demonstrate the modelling pipeline and should not be interpreted as clinical findings.

## Part B – Hospital Capacity Digital Twin

The digital twin is a discrete-event hospital bed-capacity simulation implemented using SimPy.

It models:

- Patient arrivals using a Poisson arrival process.
- Hospital admissions, bed allocation and discharges.
- Length of stay and readmission risk.
- Readmission events and return delays.
- Bed occupancy and blocked admissions.
- Risk-based discharge-support policies targeting the highest-risk patients.

### Simulation Design

- Risk and length-of-stay values are sampled together from the Synthea risk-score table.
- Out-of-fold Logistic Regression probabilities from Part A are used as risk scores.
- The base scaled hospital has 80 beds and an arrival multiplier of 20.
- Each scenario simulates 365 days following a 60-day warm-up period.
- 30 replications are performed per scenario.
- Policy effectiveness is assumed to be 20% by default and varied between 10% and 30% during sensitivity analysis.
- Patients arriving when no bed is available are counted as blocked admissions; no waiting queue is modelled.

### Simulation Validation

The baseline simulation was compared against historical Synthea occupancy.

| Measure | Historical | Simulated |
|---|---:|---:|
| Mean occupancy | 3.57 | 3.57 |
| Standard deviation | 2.12 | 1.90 |
| 95th percentile | 7 | 7 |
| Maximum occupancy | 15 | 16 |

After scaling to the base hospital configuration, mean occupancy was approximately 68.5 beds, with 118 blocked admissions per simulated year.

### Policy Simulation Results

Estimated outcomes per simulated year under the base configuration:

| Scenario | Readmissions prevented | Bed-days saved | Blocked admissions |
|---|---:|---:|---:|
| No policy | 0.0 | 0.0 | 118.0 |
| Top 5% supported | 21.3 | -89.8 | 116.6 |
| Top 10% supported | 36.7 | -11.9 | 116.5 |
| Top 20% supported | 62.9 | 221.0 | 92.0 |

Values are means across 30 replications. The intervention effectiveness is an explicit simulation assumption, not an effect estimated from clinical data.

Key interpretation:

- Supporting the top 10% of discharges prevented approximately 37 readmissions per simulated year, around 7% of baseline annual readmissions.
- The top-10% policy did not demonstrate a clear improvement in bed-days saved or blocked admissions.
- The top-20% policy showed a modest but statistically clearer bed-day saving of approximately 221 days per simulated year.
- Sensitivity analysis showed that readmission reductions were more consistent than improvements in bed capacity, which depended on the assumptions and hospital operating conditions.

The simulation is a scenario-testing tool, not evidence that a real discharge-support intervention would achieve these effects.

## Part C – Local LLM Text-to-SQL Assistant

Part C implements a natural-language interface that allows users to query hospital admission data without manually writing SQL.

A question is sent to a locally hosted Qwen language model through LM Studio. The model generates SQL, which is validated through SQLGlot-based guardrails before execution against the read-only DuckDB database.

### Architecture

```text
Natural-language question
          |
          v
   Local Qwen model
       (LM Studio)
          |
          v
   SQL generation
          |
          v
  SQLGlot guardrails
          |
          v
 Read-only DuckDB worker
          |
          v
     Query results
          |
          v
    Streamlit display
```

### Implementation

**1. Local LLM Integration**

- Qwen2.5 7B Instruct and Qwen3-VL 4B Instruct evaluated.
- Models served locally through LM Studio's OpenAI-compatible API.
- Prompt-based SQL generation using the approved database schema.

**2. Healthcare Semantic Layer**

- Adds healthcare-specific definitions and interpretation guidance to the model prompt.
- Defines concepts such as 30-day readmission (`readmit_30d`), length of stay (`los_days`), patient, admission and risk.
- Evaluated against schema-only prompting to measure the effect of semantic context.

**3. SQL Guardrails and Execution Safety**

- Allows only SELECT or UNION-style read queries.
- Restricts queries to approved tables: `syn_stays` and `syn_risk_scores`.
- Allows at most one INNER JOIN between the approved tables, matching on `PATIENT`, `START` and `STOP`.
- Restricts SQL functions through an allow-list.
- Rejects destructive SQL, unauthorized tables, cross-database references and file-reading functions.
- Executes queries using a read-only DuckDB connection in a separate worker process.
- Enforces a 12-second execution timeout.
- Caps query results at 1,000 rows.

The automated test suite recorded in the final report contains 25 tests covering valid queries, unsafe SQL, joins, file reads and timeout behaviour.

**4. Benchmark Evaluation**

- 50 manually prepared natural-language questions.
- 19 easy, 23 medium and 8 hard questions.
- Each question has a reference SQL query.
- Generated query results are compared against reference results.
- Strict execution accuracy is used as the primary evaluation metric.

### Part C – Text-to-SQL Evaluation Results

Strict execution accuracy on the 50-question benchmark:

| Model | Schema-only Prompt | With Semantic Layer |
|---|---:|---:|
| Qwen3-VL 4B | 82% (41/50) | 92% (46/50) |
| Qwen2.5 7B | 76% (38/50) | 72% (36/50) |

Key observations:

- Qwen3-VL 4B achieved 92% strict execution accuracy with the semantic layer.
- The semantic layer improved Qwen3-VL 4B performance by 10 percentage points.
- The semantic layer did not produce a measurable improvement for Qwen2.5 7B.
- Some Qwen2.5 7B failures were caused by hardware-related memory pressure and timeouts.
- The two models were evaluated on different machines, so their comparison is partly confounded by hardware differences.

A separate lenient re-scoring analysis is included in the final report. The strict results above remain the primary benchmark results.

## Integrated Streamlit Dashboard

The three project components are integrated into a single Streamlit application.

Launch the application from the project root:

```bash
streamlit run app/app.py
```

### Starting the Local LLM

The Text-to-SQL assistant requires a locally running Qwen model through LM Studio.

1. Open LM Studio.
2. Load a compatible Qwen model.
3. Start the local API server.

Default endpoint:

```text
http://127.0.0.1:1234/v1
```

The default model identifier is `qwen2.5-7b-instruct`. If using a different model, configure the `LLM_MODEL` environment variable to match the loaded model identifier.

### Dashboard Modules

**1. Cohort Overview**
- Patient and hospital-stay statistics.
- Readmission rates and trends.
- Model evaluation and risk-analysis visualisations.
- Calibration and SHAP results.

**2. Text-to-SQL Assistant**
- Accepts natural-language hospital data questions.
- Generates SQL using a local Qwen model.
- Validates SQL before execution.
- Displays generated SQL and query results.

**3. Digital Twin Simulator**
- Configurable bed capacity and arrival multiplier.
- Adjustable risk-targeted discharge-support policies.
- Configurable intervention effectiveness, simulation duration and replications.
- Displays occupancy, readmissions, blocked admissions and simulation outcomes.

## Project Structure

```text
Hospital_Decision_Support_Tool/
│
├── app/
│   └── app.py
│
├── config/
│
├── docs/
│   ├── ASSUMPTIONS.md
│   ├── HANDOFF_B.md
│   └── MODEL_CARD.md
│
├── eval/
│   ├── questions.csv
│   ├── evaluate_llm.py
│   ├── compare_models.py
│   └── results/
│
├── notebooks/
│
├── reports/
│   ├── figures/
│   └── tables/
│
├── scripts/
│
├── simulation/
│   └── simulate.py
│
├── src/
│   └── assistant/
│       ├── guardrails.py
│       ├── llm_client.py
│       ├── query_worker.py
│       ├── schema.py
│       ├── semantic_layer.txt
│       └── text_to_sql.py
│
├── tests/
│   ├── test_guardrails.py
│   ├── test_guardrails_join.py
│   └── test_text_to_sql.py
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Limitations and Responsible Use

- Synthea is synthetic and its readmission patterns are partly generator-driven.
- UCI contains diabetic inpatient encounters from 1999–2008, with no admission dates; it supports model evaluation but not the hospital simulation.
- LACE inputs were approximated, so its performance is a lower-bound comparison.
- The simulated intervention effectiveness is assumed, not clinically estimated.
- The simulation has no waiting queue and simplifies returning patients' characteristics.
- The Text-to-SQL benchmark contains 50 questions, so accuracy estimates have uncertainty.
- Different hardware conditions affected the Qwen2.5 7B timeout results.
- SQL guardrails reduce unsafe query execution but do not guarantee that generated answers are correct.

Only synthetic and open, de-identified data were used. The LLM runs locally, and the assistant executes read-only queries against approved database tables.

**This project is an academic decision-support prototype and is not validated or intended for clinical use.**

## Team Contributions

| Team Member | Contribution |
|---|---|
| PD Nivedh | Part A – Data acquisition, ETL, cohort construction, preprocessing, EDA, readmission models, LACE baseline, calibration, conformal prediction, subgroup analysis, SHAP, temporal validation, risk scores and model card. |
| Akshaya K P | Part B – Digital-twin simulation, validation, discharge-support policy experiments and sensitivity analysis. |
| Ayana Santhosh Khan | Part C – Local LLM Text-to-SQL assistant, healthcare semantic layer, SQL guardrails and tests, benchmark evaluation and Streamlit dashboard integration. |

All team members contributed to the final report and presentation.

## References

1. Walonoski, J., et al. (2018). Synthea: An approach, method, and software mechanism for generating synthetic patients and the synthetic electronic health care record. *Journal of the American Medical Informatics Association, 25*(3), 230–238.

2. Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999–2008. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J

3. Strack, B., et al. (2014). Impact of HbA1c measurement on hospital readmission rates: Analysis of 70,000 clinical database patient records. *BioMed Research International*, 2014, 781670.

4. van Walraven, C., et al. (2010). Derivation and validation of an index to predict early death or unplanned readmission after discharge from hospital to the community. *Canadian Medical Association Journal, 182*(6), 551–557.

5. Collins, G. S., Reitsma, J. B., Altman, D. G., & Moons, K. G. M. (2015). Transparent reporting of a multivariable prediction model for individual prognosis or diagnosis (TRIPOD): The TRIPOD statement. *BMJ, 350*, g7594.

6. Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 785–794.

7. Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems 30*.

8. Guo, C., Pleiss, G., Sun, Y., & Weinberger, K. (2017). On calibration of modern neural networks. *Proceedings of the 34th International Conference on Machine Learning*.

9. Vovk, V., Gammerman, A., & Shafer, G. (2005). *Algorithmic Learning in a Random World*. Springer.

10. Angelopoulos, A. N., & Bates, S. (2021). A gentle introduction to conformal prediction and distribution-free uncertainty quantification. arXiv:2107.07511.

11. Little, J. D. C. (1961). A proof for the queuing formula L = λW. *Operations Research, 9*(3), 383–387.

12. Team SimPy. SimPy: Discrete event simulation for Python. https://simpy.readthedocs.io

13. Raasveldt, M., & Mühleisen, H. (2019). DuckDB: An embeddable analytical database. *Proceedings of the 2019 International Conference on Management of Data (SIGMOD)*, 1981–1984.

14. Qwen Team (2024). Qwen2.5 technical report. arXiv:2412.15115.

15. Qwen Team (2025). Qwen3-VL technical report. arXiv:2511.21631.

16. Mao, T., et al. SQLGlot: A Python SQL parser and transpiler. https://github.com/tobymao/sqlglot

17. LM Studio. Local LLM runtime. https://lmstudio.ai

18. Streamlit Inc. Streamlit: A faster way to build and share data apps. https://streamlit.io

## Code and Data Availability

Source code: [GitHub – Hospital Decision Support Tool](https://github.com/pdnivedh/Hospital_Decision_Support_Tool)

The datasets and generated DuckDB database are not included in the repository. Synthea data can be generated locally using the command above, and the UCI dataset can be obtained from the UCI Machine Learning Repository under the CC BY 4.0 license.
