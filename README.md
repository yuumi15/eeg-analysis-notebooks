<div align="center">

# 🧠 EEG Analysis Notebooks

**From a single sine wave to real brain rhythms: hands-on EEG analysis with MNE-Python**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuumi15/eeg-analysis-notebooks/blob/main/eeg_time_frequency_psd.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![MNE](https://img.shields.io/badge/MNE--Python-latest-1D9E75)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)

</div>

---

## 📖 About

These notebooks teach EEG analysis step by step, building intuition with simulated signals before applying each method to real recordings. I created them for the **African Brain Data Network (ABDN) EEG Fellowship**, where I lead weekly analysis sessions for fellows across Africa.

Every notebook runs end to end in Google Colab. You don't need to install anything locally or bring your own data.

## 📚 Notebooks

| Notebook | Topic | Open |
|---|---|---|
| [`eeg_time_frequency_psd.ipynb`](eeg_time_frequency_psd.ipynb) | Fourier transform & power spectral density | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuumi15/eeg-analysis-notebooks/blob/main/eeg_time_frequency_psd.ipynb) |

## What's inside: Time-Frequency Analysis & Power Spectra

**Part A · Why frequency?**
Mix theta (6 Hz), alpha (10 Hz) and beta (20 Hz) into one synthetic "EEG" signal, and see why the time domain hides what the frequency domain makes obvious.

**Part B · The Fourier transform**
- Recover all three hidden rhythms with the FFT, and check that power scales with amplitude²
- **Frequency resolution:** why a 0.5 s window blurs 10 and 11 Hz together while a 4 s window separates them
- **Nyquist limit:** what the sampling rate allows you to see
- **Non-stationarity:** a signal that switches from alpha to beta shows why a single FFT loses *when* rhythms occur

**Part C · Power spectra on real EEG with MNE-Python**
- Raw single-epoch FFT vs the **Welch method**, and why averaging windows gives a reliable estimate
- Reading a PSD: the 1/f slope, the alpha peak, line noise and muscle artifacts
- **Topographic maps** of delta, theta, alpha and beta power
- **Comparing conditions:** do two experimental conditions differ in any frequency band?

## Quick start
**In the browser (recommended):** click the **Open in Colab** badge and run the cells from top to bottom.

**Locally:**
```bash
git clone https://github.com/yuumi15/eeg-analysis-notebooks.git
cd eeg-analysis-notebooks
pip install mne numpy matplotlib jupyter
jupyter notebook
```

## Data
The notebook loads your own preprocessed epochs (`.fif`) if you have them. Otherwise it automatically falls back to MNE's open **sample dataset** (auditory left vs right stimuli), so it always runs.
