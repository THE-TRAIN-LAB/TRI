# Topological Resilience Index (TRI) for AI-Native Wireless Receivers

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/TRI_Simulation.ipynb)

Companion simulation code for the paper:

> **"Resilience Characterization of AI-Native Wireless Receivers via Persistent Homology"**
> Christo Kurisummoottil Thomas, TRAIN Lab, Worcester Polytechnic Institute
> IEEE GLOBECOM 2026

---

## What This Code Does

This notebook implements and evaluates the **Topological Resilience Index (TRI)** — a scalar metric that monitors the health of a deep learning-based OFDM receiver in real time and provides early warning of channel distribution shifts *before* BER degrades.

TRI combines three persistence exponents computed over the receiver's loss landscape, parameter trajectory, and channel-state manifold:

```
TRI(t) = 0.40 · Φ_LS(t)  +  0.35 · Φ_PM(t)  +  0.25 · Φ_CM(t)
```

The notebook reproduces all numerical results in the paper:

- **Table II** — Warning lead (symbols) and post-adaptation TRI across 10 ITU-R channel shift scenarios
- **Fig. 1** — TRI dynamics (Φ_LS, Φ_PM, Φ_CM), BER evolution, and 94-symbol warning lead for UMa→RMa
- **Fig. 2** — Warning lead vs. shift rate λ; post-adaptation BER comparison across adaptation strategies
- **Fig. 3** — Persistence diagrams (pre-shift vs. during-shift) and post-adaptation TRI heatmap

---

## Quickstart

### Run on Google Colab (recommended)

1. Open the notebook in Colab using the badge above
2. Go to **Runtime → Change runtime type → T4 GPU**
3. Run all cells in order (Cell 1 installs dependencies automatically)

### Run locally

```bash
pip install torch gudhi scikit-learn scipy matplotlib numpy
jupyter notebook TRI_Simulation.ipynb
```

---

## Notebook Structure

| Section | Description |
|---|---|
| 1. Install Dependencies | Installs `gudhi`, `scikit-learn`, `scipy` |
| 2. Configuration | All hyperparameters in one `CFG` dict |
| 3. ITU-R Channel Models | UMa, UMi, RMa, InH, InF-DH (3GPP TR 38.901) |
| 4. AI-Native Receiver | ResNet-4 block OFDM receiver (PyTorch) |
| 5. Pilot Loss and SGD Adaptation | Online gradient adaptation logic |
| 6. Persistent Homology | Vietoris–Rips filtration via Gudhi |
| 7. TRI Computation | Online TRI computer (Φ_LS, Φ_PM, Φ_CM) |
| 8. Single-Trial Simulation | Full trial: pre-train → shift → adapt |
| 9. Warning Lead Metrics | TRI vs. BER threshold crossing computation |
| 10. Full Experiment | 10 scenarios × 3 λ values × N_TRIALS runs |
| 11–14. Figures 1–3 | Paper figure generation |
| 15. Update Paper Numbers | Prints all numbers needed for the paper |

---

## Key Parameters

Set these in **Cell 2 (Configuration)** before running:

| Parameter | Default | Description |
|---|---|---|
| `N_TRIALS` | 10 | Monte Carlo trials per scenario (100 for paper) |
| `n_pretrain` | 2000 | Pre-shift Adam steps |
| `T` | 800 | Total OFDM symbols per trial |
| `t_star` | 250 | Channel shift time |
| `snr_db` | 15.0 | SNR in dB |
| `hidden_dim` | 256 | ResNet hidden dimension |
| `N` | 64 | OFDM subcarriers |

**Trade-off between speed and accuracy:**

| `N_TRIALS` | Estimated runtime (T4 GPU) | Use for |
|---|---|---|
| 2 | ~5–8 min | Smoke test |
| 10 | ~25–40 min | Trend verification |
| 100 | ~3–5 hours | Full paper results |

---

## Channel Shift Scenarios

The experiment evaluates all 10 ITU-R pairwise transitions:

| Source | Target |
|---|---|
| UMa | RMa, InH |
| UMi | RMa, InF-DH, UMa |
| InH | UMa, UMi |
| RMa | UMi, InH |
| InF-DH | UMa |

Shift rate λ controls how abruptly the channel transitions: λ=0.1 (gradual), λ=1.0 (moderate), λ=10.0 (abrupt).

---

## Outputs

All results are saved automatically:

- `tri_results/` — Per-scenario JSON result files (cached, resumable)
- `fig1_tri_dynamics.pdf/.png` — Figure 1
- `fig2_metrics.pdf/.png` — Figure 2
- `fig3_persistence.pdf/.png` — Figure 3
- `fig1_data.mat`, `fig2a_data.mat`, `fig3c_data.mat` — MATLAB-compatible data files for figure reproduction

To export `.mat` files for MATLAB figure scripts, run the export cell at the end of the notebook.

---

## MATLAB Figure Scripts

The repository also includes standalone MATLAB scripts to regenerate publication-quality figures from the `.mat` output files:

| Script | Figure | Requires |
|---|---|---|
| `fig1_tri_dynamics.m` | TRI dynamics + BER + warning lead | `fig1_data.mat` |
| `fig2_metrics.m` | Warning lead vs λ + BER bar chart | `fig2a_data.mat` |
| `fig3_persistence.m` | Persistence diagrams | `fig3_persistence_data.mat` |
| `fig4_heatmap.m` | Post-adaptation TRI heatmap | `fig3c_data.mat` |

Place the `.mat` files in the same folder as the scripts and run in MATLAB R2020b or later.

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `torch` | ≥ 2.0 | ResNet receiver, GPU training |
| `gudhi` | ≥ 3.8 | Vietoris–Rips persistent homology |
| `numpy` | ≥ 1.24 | Channel simulation, signal processing |
| `scipy` | ≥ 1.10 | Statistical tests, `.mat` export |
| `scikit-learn` | ≥ 1.2 | PCA for parameter trajectory |
| `matplotlib` | ≥ 3.7 | Figure generation |

---

## Reproducibility Notes

To exactly match the paper results:
- Set `N_TRIALS = 100` and use a T4 GPU runtime
- Channel models follow 3GPP TR 38.901 (same as Sionna defaults)
- Results are cached to `tri_results/` after each scenario — if the Colab session disconnects, re-run from Cell 10 and cached scenarios will be skipped automatically

---

## Citation

If you use this code, please cite:

```bibtex
@inproceedings{thomas2026tri,
  title     = {Resilience Characterization of {AI}-Native Wireless Receivers
               via Persistent Homology},
  author    = {Thomas, Christo Kurisummoottil},
  booktitle = {Proc. IEEE Global Communications Conference (GLOBECOM)},
  year      = {2026}
}
```

---

## Contact

Christo Kurisummoottil Thomas
TRAIN Lab, ECE Department, Worcester Polytechnic Institute
[cthomas@wpi.edu](mailto:cthomas@wpi.edu) | [trainlab.wpi.edu](https://trainlab.wpi.edu)
