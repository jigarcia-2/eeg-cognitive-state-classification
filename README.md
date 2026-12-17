# EEG Cognitive State Classification

Classification of three cognitive states from multichannel EEG using spectral, amplitude and complexity features. Final project for the Signal Processing course, MSc in Data Science (ITBA), 2026.

## Dataset

- OpenBCI recording via OpenViBE / LSL, sampled at 250 Hz
- 16 channels recorded, 8 EEG channels kept (ch_1 to ch_8); inertial and auxiliary channels discarded
- 3 conditions from one subject:
  - **Baseline:** resting, eyes open
  - **Eyes closed:** resting, eyes closed
  - **Images:** viewing emotional images
- Electrode montage (10-20 positions) not documented in the source files
- Raw recordings are not included in this repository

## Objective

Test whether short EEG windows carry enough information to tell apart rest, eyes closed and visual-emotional stimulation, and which channels and features drive the separation.

## Methods

- **Filtering:** 4th-order Butterworth band-pass, 0.5–30 Hz, zero-phase (`filtfilt`)
- **Windowing:** 2 s windows (500 samples) with 50% overlap; windows with amplitude above ±100 µV rejected as artifacts
- **Final sample:** 494 windows (174 baseline, 177 eyes closed, 143 images)
- **Features:** 13 per channel × 8 channels = 104
  - Band power (Welch): delta 0.5–4, theta 4–8, alpha 8–13, beta 13–30 Hz
  - Amplitude: peak-to-peak, RMS, crest factor
  - Complexity: Shannon entropy, Hjorth activity / mobility / complexity, Petrosian fractal dimension, peak count
- **Models:** LDA, Logistic Regression, linear SVM, RBF SVM, Random Forest (200 trees)
- **Evaluation:** stratified 5-fold cross-validation, accuracy and F1; Random Forest importance for interpretation

## Key Results

| Task | Best model | Accuracy | F1 |
|---|---|---|---|
| Eyes closed vs baseline | SVM (RBF) | 0.912 ± 0.031 | 0.919 ± 0.027 |
| Images vs baseline | Logistic Regression | 0.997 ± 0.006 | 0.997 ± 0.007 |
| 3 classes | LDA | 0.933 ± 0.014 | — |

- Multiclass errors were concentrated in baseline windows predicted as eyes closed (17/174), both resting states; all image windows were classified correctly (143/143)
- Delta dominated relative power in every condition (about 59–70%)
- Images showed about twice the beta power of baseline (16.5% vs 8.5%)
- Alpha was similar across conditions (8–12%), so the expected alpha increase with eyes closed was not seen
- Top features: Hjorth mobility and activity of ch_1 for eyes closed; beta power of ch_7 and ch_8 for images

![Relative power by condition](figures/02_relative_power_heatmap.png)

![Multiclass confusion matrix](figures/04_confusion_matrix_multiclass.png)

## Clinical interpretation

- The higher beta during image viewing fits increased cortical activation and attention during emotional stimulation
- The eyes-closed separation relies mostly on Hjorth and amplitude features of ch_1 and ch_2, which likely capture eye opening and closing rather than the occipital alpha described by Berger
- The missing alpha effect may reflect the unknown montage, residual slow artifacts (high delta) and the use of relative power, which hides absolute changes

## Limitations

- Undocumented montage, so results can't be mapped to brain regions
- 50% window overlap creates correlated samples and may inflate cross-validation metrics
- Single subject; no generalization across people

## Project Structure

```text
eeg-cognitive-state-classification/
├── README.md
├── requirements.txt
├── notebooks/
│   └── eeg_analysis.ipynb
├── figures/
│   ├── 01_preprocessing_filtering.png
│   ├── 02_relative_power_heatmap.png
│   ├── 03_relative_power_by_condition.png
│   ├── 04_confusion_matrix_multiclass.png
│   ├── 05_top_features_eyes_closed.png
│   └── 06_top_features_images.png
└── docs/
    └── report.pdf
```

## Technical Stack

Python · NumPy · pandas · SciPy · scikit-learn · Matplotlib · seaborn

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/eeg_analysis.ipynb
```
