# Data access

The notebook does not redistribute any raw recordings. Download the public datasets yourself and point the notebook's settings cell at your folder.

| Dataset | Used for | Where |
|---|---|---|
| NeuroTycho anesthesia recordings (macaque ECoG, propofol and ketamine; Nagasaka et al. 2011; Yanagawa et al. 2013) | all control and forecasting experiments | NeuroTycho project site |
| VitalDB (surgical patients; Lee et al. 2022) | human premise tests | vitaldb.net and PhysioNet |
| Cambridge propofol sedation EEG (Chennu et al. 2016) | human premise tests | repository described in the paper |

Check each dataset's own terms of use before downloading. Notebook Cells F0 to G4 contain resumable downloaders and a VitalDB eligibility screen.

Derived data (10-s feature blocks, latent states, model weights, frozen tuning and pre-registration JSON files, per-episode results) should be deposited separately, for example in the same Zenodo record as this code.
