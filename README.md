# TrackWatch — Research-informed bias detection and mitigation

**Course:** Trustworthy AI, MSc AI & Data Science, FH Technikum Wien (Winter 2026) · **Group project** — team: [add names]

## Question
Can sensor measurement differences and unequal inspection coverage lead a railway-inspection ranking model to systematically miss defects on some routes, countries or scanner types?

## What we did
- Built a research-grounded **synthetic simulation** of the UC6 data catalogue (ground-penetrating radar, axle-box vibration, track geometry), with an explicit assumption register stating which values come from sources and which are simulated.
- **EDA before modelling** to surface measurement bias (same severity, different sensor responses) and verification bias (labels only exist where inspections happened).
- Compared mitigation strategies against a baseline: sensor calibration, device-specific thresholds, and **inverse probability weighting (IPW) with an independent audit** to correct verification bias.
- Evaluated on a locked test set with confidence intervals, positivity checks, device-level disaggregation and an MNAR stress test.
- Defined **measurable fairness specifications** per stakeholder (e.g. worst-group recall ≥ 0.90 at fixed capacity), each with an owner and a failure action.

## Key result
The baseline failed every fairness specification. Calibration and device thresholds closed route and scanner gaps but left hidden device-level bias. The final strategy (A3) passed all five specifications, with worst-group recall 0.93 and a workload ratio of 1.4.

## Stack
Python · NumPy · pandas · scikit-learn · SciPy · Matplotlib

## Note
All data is synthetic. Fairness thresholds are illustrative prototype values, not regulatory limits.
