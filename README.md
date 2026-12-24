# Manifold-state closed-loop anesthesia control with a Neural ODE plant model

Research code for a simulation study asking whether controlling anesthetic dosing in a learned three-dimensional neural state space (Neural ODE plant model, model predictive control) outperforms controllers that regulate a single EEG-derived scalar index, in propofol and ketamine.

**Status: research software. Simulation only. Not a medical device and not validated for any clinical use.** No control action was ever applied to an animal or a human. The results are from recorded macaque ECoG (virtual patients identified from the recordings); the manuscript reports the negative and mixed findings as they came out.

## Contents
- `closed_loop_drug_controller_v13.ipynb`: the single analysis notebook (outputs stripped). Replace it with the final notebook that includes Block N before archiving.
- `requirements.txt`: packages imported by the notebook (unpinned).
- `DATA_ACCESS.md`: how to obtain the public datasets.
- `CITATION.cff`, `LICENSE` (MIT, change before release if you prefer another license).

## Running it
1. Open the notebook in Google Colab and mount Google Drive.
2. Run Cell 0, then Cell P0 (auto-save layer). After a restart run Cell P1 to resume.
3. Download the data (Block F/G) and run Blocks A to E in order, then H (comparators), I (human premise tests), J (robustness), K and L (audit, amendments, published PK models), and N (horizon-corrected re-run and held-out evaluation).
4. Do not run Cell 9.8 again after the first frozen tuning: it would re-tune and break the pre-registration.

## Held-out protocol
The held-out sessions are opened exactly once, after the pre-registration files (`preregistration.json`, `preregistration_H.json`, `preregistration_B.json`, `preregistration_N.json`) are written. Each held-out cell refuses to run twice and checks the file checksums. Any change to a frozen parameter needs a new, dated amendment file; nothing is overwritten.

## Reproducibility notes
- Seeds for tuning, training, validation, calibration and evaluation are disjoint ranges defined in the settings cells.
- Per-cell results are cached to Drive by the auto-save layer; paths in the notebook use `/content/drive/MyDrive/...` and some are placeholders to edit.
- Run times: embedding and Neural ODE fitting take minutes per session; RL training and the stress grids take tens of minutes to hours.

## Citation
See `CITATION.cff`. Add the DOI of the archived release once created.
