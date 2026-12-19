# Tower-to-Blade: Virtual Sensor for Blade Root Bending Moments

Estimation of blade 1 root bending moments (`RootMxb1`, `RootMyb1`, `RootMzb1`) from SCADA measurements and tower base moments using OpenFAST time-series data (161 simulations, 600 s at 100 Hz).

## Notebook Structure
- **Preparation & Step 0:** Data loading, leak-free train/val/test split (32 imposed test simulations), scaling on train only, and preliminary analysis.
- **Part I — PLS (Colab):** Linear baseline with reconstructed rotor azimuth (`T_CAL = 3 s`), input set comparison, validation/test metrics, and regime/WS/TI analysis.
- **Part II — MLP (Colab):** Non-linear static baseline (`(64,)` vs `(128, 64)`) at 10 Hz without azimuth, compared against PLS without azimuth, including rainflow DEL at 100 Hz.
- **Part III — LSTM (Kaggle):** Temporal models at 100 Hz (`8→3` single-step with regime/WS/TI analysis, `8→3` direct multi-step, `11→3` NARX reference, and `8→11` closed-loop recursive rollout).

## How to Run
- **Parts I & II (Colab):**
  1. Place the 161 CSV files in Google Drive and update `DATA_DIR` in Section 1.1.
  2. Install `rainflow==3.2.0` if needed.
  3. Run cells in order (`Runtime > Run all`).
- **Part III (Kaggle):**
  1. Attach the dataset to a Kaggle notebook (switched from Colab due to stability/memory issues) and update `KAGGLE_INPUT_DIR`.
  2. Run the setup cells first, then run the desired LSTM configuration block.

## Dependencies
`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `joblib`, `rainflow==3.2.0`, `tensorflow`

## Outputs
- **Parts I & II:** Saved to `SAVE_DIR` on Google Drive (`comparaison_PLS_MLP.csv`, `DEL_MLP_vs_OpenFAST.csv`, trained models and scalers).
- **Part III:** Saved per run in `/kaggle/working/Data_batches/runs/` (metrics CSV/JSON, plots, and exported `runs.zip`).

## Note
The final side-by-side comparison across all three models (PLS, MLP, LSTM) on the 32 common test simulations will be presented during the final presentation.
