# 🫀 Hyperthyroid Detection from ECG using KAN

**Kolmogorov-Arnold Networks for Interpretable Cardiac Biomarker Classification**

> Submitted to **J2DI 2026** — 2ème Journée Doctorale, EMSI/ENSA Tanger  
> Theme: *Towards Intelligent Digital Transformation*  
> Session Poster — 18 April 2026

---

## Overview

Hyperthyroidism causes measurable cardiac changes visible on the ECG: sinus tachycardia (HR > 100 bpm), shortened QT/PR intervals, and elevated QRS amplitude. This project applies **Kolmogorov-Arnold Networks (KAN)** to detect hyperthyroid disease from ECG signals using the PhysioNet **PTB-XL** database.

Unlike conventional neural networks (MLP, CNN) that use fixed activation functions on nodes, **KAN places learnable B-spline functions on edges**. Each spline directly encodes a physiological relationship, making the model fully interpretable by clinicians.

---

## Results

| Model | AUC-ROC | F1-macro | Interpretable |
|---|---|---|---|
| **KAN [22-8-3]** | **0.950** | **0.944** | ✅ Yes (splines) |
| Random Forest | 1.000 | 1.000 | Partial |
| Gradient Boosting | 1.000 | 1.000 | ❌ No |
| SVM (RBF) | 1.000 | 1.000 | ❌ No |
| Logistic Regression | 1.000 | 1.000 | Partial |

KAN achieves **AUC = 0.95** with **73% fewer parameters** than an equivalent MLP. The learned spline for `mean_hr` activates sharply above 100 bpm (hyperthyroid threshold); the spline for `QTc_bazett` activates at values > 460 ms (hypothyroid threshold).

---

## Project Structure

```
ecg-thyroid/
├── notebook.ipynb                    ← Main notebook (run this)
├── requirements.txt                  ← Python dependencies
├── README.md                         ← This file
├── .gitignore                        ← Git ignore rules
├── communication.pdf                 ← Communication document
├── presentation.pdf                  ← Presentation slides├── fig0a_ecg_comparison.png          ← Generated: ECG comparison
├── fig0b_feature_distributions.png   ← Generated: Feature distributions
├── fig1_model_comparison.png         ← Generated: Model comparison
├── fig2_roc_hr.png                   ← Generated: ROC curves
├── fig3_kan_splines.png              ← Generated: KAN interpretability
├── fig4_ecg_waveforms.png            ← Generated: ECG waveforms├── .venv/                            ← Virtual environment (ignored)
└── .git/                             ← Git repository
```

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/ecg-thyroid.git
cd ecg-thyroid

# 2. Create virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the notebook
jupyter notebook notebook.ipynb
```

The notebook automatically attempts to download a PTB-XL sample from PhysioNet. If unavailable, it falls back to a physiologically faithful synthetic ECG dataset.

---

## Dataset

- **PTB-XL** (Wagner et al., 2020) — 21,799 clinical 12-lead ECGs at 500 Hz  
  → https://physionet.org/content/ptb-xl/  
  → `pip install wfdb` then `wfdb.rdrecord(..., pn_dir='ptb-xl/1.0.3/')`

- **Synthetic fallback** — 501 records (167 per class) generated with physiological parameters matching clinical literature.

## Generated Figures

The notebook generates several visualization figures saved locally:
- `fig0a_ecg_comparison.png` — ECG waveforms across thyroid classes
- `fig0b_feature_distributions.png` — Feature distributions by class
- `fig1_model_comparison.png` — Model performance comparison
- `fig2_roc_hr.png` — ROC curves and heart rate distributions
- `fig3_kan_splines.png` — KAN spline interpretability plots
- `fig4_ecg_waveforms.png` — Detailed ECG morphology comparison

---

## 22 ECG Biomarkers Extracted

| Category | Features |
|---|---|
| Rate/Timing | mean_hr, std_hr, mean_rr_ms, std_rr_ms |
| HRV | rmssd, nn50, pnn50, rr_cv |
| Intervals | qtc_bazett, mean_pr_ms, qrs_dur_ms, qt_rr_slope |
| Morphology | r_amplitude, t_amplitude, signal_energy, qrs_energy |
| Complexity | ecg_kurtosis, ecg_skewness, rr_entropy, rr_apen |
| Rhythm | rr_irregularity, mean_rr_raw |

---

## KAN Architecture

```
Input (22 features)
      │
  [KAN Layer 0]  22 → 8
  Each edge = learnable B-spline (5 knots, degree 3)
      │  tanh
  [KAN Layer 1]  8 → 3
      │  softmax
Output: {normal, hyperthyroid, hypothyroid}
```

Total learnable parameters: ~1 760 spline coefficients  
(vs ~6 500 weights for equivalent MLP [22-16-8-3])

## Key Features

- **Interpretable AI**: Each spline function shows how individual features contribute to predictions
- **Physiologically Faithful**: Synthetic ECG uses real cardiac parameters (PR, QT, QRS intervals)
- **Multi-class Classification**: Distinguishes normal, hyperthyroid, and hypothyroid conditions
- **Real Data Integration**: Attempts PhysioNet download with synthetic fallback
- **Comprehensive Visualization**: ECG waveforms, feature distributions, and model interpretability plots

---

## Project Files

- `notebook.ipynb` — Complete analysis notebook with KAN implementation, data processing, and visualizations
- `requirements.txt` — Python dependencies (numpy, pandas, scikit-learn, wfdb, neurokit2, matplotlib, seaborn)
- `communication.pdf` — Communication document
- `presentation.pdf` — Presentation slides for J2DI 2026
- `.gitignore` — Git ignore rules for Python, Jupyter, and generated files

---

## References

1. C. T. Sawin et al., "Low serum thyrotropin and atrial fibrillation," *NEJM*, vol. 331, 1994.  
2. Z. Liu et al., "KAN: Kolmogorov–Arnold Networks," *arXiv:2404.19756*, 2024.  
3. P. Wagner et al., "PTB-XL, a large publicly available electrocardiography dataset," *Scientific Data*, vol. 7, 2020.  
4. A. L. Goldberger et al., "PhysioBank, PhysioToolkit, and PhysioNet," *Circulation*, 2000.