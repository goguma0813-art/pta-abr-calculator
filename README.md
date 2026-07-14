# PTA–ABR Concordance Calculator

A web-based clinical decision-support tool that estimates the expected **click-evoked auditory brainstem response (ABR)** threshold from **pure-tone audiometry (PTA)** thresholds, using machine-learning regression models.

**Live tool:** https://USERNAME.github.io/pta-abr-calculator/ *(URL finalized after deployment)*

## What it does

Enter the six PTA air-conduction thresholds (250, 500, 1000, 2000, 4000, 8000 Hz) and the tool returns the physiologically expected click-ABR threshold. The magnitude of deviation between the measured and the model-expected ABR can be used as an objective, examiner-independent screening signal for audiometric inconsistency (e.g., non-organic / exaggerated hearing loss).

## Model

- **Development cohort:** 612 reliability-vetted ears (train 428 / test 184), sensorineural-hearing-loss–predominant, four-frequency PTA average > 25 dB HL (normal-hearing ears excluded to avoid the click-ABR 30 dB nHL floor).
- **Deployed models:** parsimonious linear, Ridge (L2), and Lasso (L1) regression on standardized features. Test-set MAE ≈ 5.5 dB; within ±10 dB ≈ 85%.
- **Primary predictor:** PTA at 2000 Hz (Pearson r = 0.902).
- Predictions are rounded to the nearest 10 dB (one ABR step) and constrained to 30–100 dB nHL. A typical error range (95% of test cases: ±14 dB) is shown.

The single self-contained `index.html` embeds the standardized-space model coefficients; no external dependencies, network calls, or data are required — it runs entirely in the browser.

## Citation

Han JS, Lim SY, Lim JH, Song Y, Park SN, Park KH, Seo J-H. *Machine Learning–Based Audiometric Reliability Assessment Using PTA–ABR Concordance Modeling.* International Journal of Audiology (under review).

## Disclaimer

For research and educational use only. This tool does not replace comprehensive audiological assessment, ABR measurement, or clinical judgment. All clinical decisions must be made by qualified professionals considering all available information.
