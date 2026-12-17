# EEG Cognitive State Classification

**Can a few seconds of EEG tell whether a person is resting, has their eyes closed, or is looking at emotional images?** Yes: with 8 channels and 2-second windows, a simple linear model separates the three states with 93% accuracy.

This project builds a full signal processing pipeline, from raw multichannel EEG to interpretable features and supervised classification. Final project for Signal Processing, MSc in Data Science (ITBA), 2026.

📄 **[Read the full report (PDF, Spanish)](report.pdf)**

![Relative spectral power by channel and condition](02_relative_power_heatmap.png)

## Why it matters

EEG is a cheap, non-invasive window into brain state. Low-density devices like the one used here (OpenBCI, 8 channels) are the kind of sensor that ends up in wearables, digital biomarkers and CNS clinical trials. The key questions are the same in all of those settings: is the signal clean, which features carry the information, and can we trust the model or is it learning artifacts?

## Dataset

- OpenBCI recording via OpenViBE / LSL, sampled at 250 Hz
- 16 channels recorded; 8 EEG channels kept (ch_1 to ch_8), inertial and auxiliary channels discarded
- 3 conditions from one subject:
  - **Baseline:** resting, eyes open
  - **Eyes closed:** resting, eyes closed
  - **Images:** viewing emotional images
- Electrode montage (10-20 positions) not documented in the source files
- Raw recordings are not included in this repository

## Pipeline

```text
Raw EEG (250 Hz, 8 ch)
   → Band-pass filter 0.5–30 Hz (Butterworth, zero-phase)
   → 2 s windows, 50% overlap
   → Artifact rejection (|amplitude| > 100 µV)
   → 104 features per window (13 per channel)
   → 5 classifiers, stratified 5-fold CV
   → Feature importance (Random Forest)
```

**1. Filtering.** A 4th-order Butterworth band-pass (0.5–30 Hz) removes slow drift and high-frequency noise. `filtfilt` runs the filter forward and backward so the signal is not shifted in time. The plot shows raw (light) vs filtered (dark) signal for each channel: the large drift at the start of the recordings disappears.

![Raw vs filtered signal](01_preprocessing_filtering.png)

**2. Windowing.** The continuous signal is cut into 2-second windows (500 samples) that overlap by 50%. Windows with any value above ±100 µV are treated as artifacts and dropped. Final sample: 494 windows (174 baseline, 177 eyes closed, 143 images).

**3. Features.** 13 features per channel × 8 channels = 104 features per window:
- **Band power (Welch):** delta 0.5–4, theta 4–8, alpha 8–13, beta 13–30 Hz
- **Amplitude:** peak-to-peak, RMS, crest factor
- **Complexity:** Shannon entropy, Hjorth activity / mobility / complexity, Petrosian fractal dimension, peak count

**4. Classification.** LDA, Logistic Regression, linear SVM, RBF SVM and Random Forest (200 trees), with standardization for the linear models. Evaluation by stratified 5-fold cross-validation (accuracy and F1).

## Results

| Task | Best model | Accuracy | F1 |
|---|---|---|---|
| Eyes closed vs baseline | SVM (RBF) | 0.912 ± 0.031 | 0.919 ± 0.027 |
| Images vs baseline | Logistic Regression | 0.997 ± 0.006 | 0.997 ± 0.007 |
| 3 classes | LDA | 0.933 ± 0.014 | — |

**Spectral profile.** Delta dominates in every condition (about 59–70%). Viewing images roughly doubles beta power compared with baseline (16.5% vs 8.5%). Alpha stays similar across conditions (8–12%), so the classic eyes-closed alpha increase is not seen.

![Relative power by condition](03_relative_power_by_condition.png)

**Where the model fails.** Almost all errors are baseline windows predicted as eyes closed: both are resting states. Image windows are never confused (143/143).

![Multiclass confusion matrix](04_confusion_matrix_multiclass.png)

**What drives each decision.** Eyes closed vs baseline is driven by Hjorth mobility and activity of ch_1 and ch_2. Images vs baseline is driven by beta power of ch_7 and ch_8.

| Eyes closed vs baseline | Images vs baseline |
|---|---|
| ![Top features eyes closed](05_top_features_eyes_closed.png) | ![Top features images](06_top_features_images.png) |

## Clinical interpretation

- Higher beta during image viewing fits increased cortical activation and attention during emotional stimulation
- The eyes-closed separation relies on ch_1 and ch_2, which likely capture eye opening and closing rather than the occipital alpha described by Berger
- The missing alpha effect may reflect the unknown montage, residual slow artifacts (high delta) and the use of relative power, which hides absolute changes

## Limitations

- Undocumented montage, so results can't be mapped to brain regions
- 50% window overlap creates correlated samples and may inflate cross-validation metrics; a time-blocked split would be a stricter test
- Single subject; no generalization across people

## Project Structure

```text
eeg-cognitive-state-classification/
├── README.md
├── requirements.txt
├── report.pdf                          # full written report (Spanish)
├── 01_preprocessing_filtering.png
├── 02_relative_power_heatmap.png
├── 03_relative_power_by_condition.png
├── 04_confusion_matrix_multiclass.png
├── 05_top_features_eyes_closed.png
└── 06_top_features_images.png
```

## Technical Stack

Python · NumPy · pandas · SciPy · scikit-learn · Matplotlib · seaborn
