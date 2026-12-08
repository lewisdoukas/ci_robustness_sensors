# Robustness of CNNs, Vision Transformers and Hybrid Models for Critical Infrastructure Scene Classification

Code, data splits and results for:

> I. Doukas, A. Temenos, A. Doulamis, N. Doulamis, D. Kalogeras. _Assessing the Robustness of CNNs, Vision Transformers, and Hybrid Models for Critical Infrastructure Scene Classification Under Dataset, Label-Space, and Temporal Shifts._ Sensors, 2026. DOI: [TBA]

## Contents

| Path                               | Description                                                                                                                                                                          |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ci_robustness_reproduction.ipynb` | All experiments: cross-dataset transfer, semantic alignment (A/B/C), confusion matrices, NAIP temporal transfer, training-budget sensitivity, site-level statistics, learning curves |
| `data_splits/aid_nwpu_splits.csv`  | AID and NWPU-RESISC45 images of the eight critical-infrastructure classes: file name, common-label-space class, split (`train`, `val`, `target`)                                     |
| `data_splits/naip_sites.csv`       | The 160 multi-temporal NAIP sites: coordinates, acquisition years, file names (File S1 of the paper)                                                                                 |
| `data_splits/naip_folds.csv`       | Spatial group and fold of every NAIP site                                                                                                                                            |
| `results/`                         | Per-run results reported in the paper (see below)                                                                                                                                    |
| `requirements.txt`                 | Software versions used for the experiments                                                                                                                                           |
| `environment.jsonl`                | Original hardware and software environment logs                                                                                                                                      |

## Results reported in the paper

| File                                                                       | Paper                                                            |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `results/cross_dataset_per_seed.csv`                                       | Table 4 (per seed)                                               |
| `results/cross_dataset_paired_tests.csv`                                   | Table 5                                                          |
| `results/semantic_alignment/`                                              | Table 6                                                          |
| `results/confusion/`                                                       | Figure 6                                                         |
| `results/temporal/main_10ep/`                                              | Tables 7, 8, 9 and Figure 7 (common protocol, 5 folds × 5 seeds) |
| `results/temporal/sens_30ep_lr3e-5/`, `results/temporal/sens_30ep_lr1e-4/` | Table 10 (training-budget sensitivity, 5 folds × 1 seed)         |

Each temporal folder contains the per-run metrics (`temporal_runs.csv`), the fold-level summary and paired tests, the per-image predictions (`temporal_preds.csv`), the per-site accuracies and the site-level bootstrap intervals, and the per-epoch training histories (`history/`).

## Data

- **AID**: https://captain-whu.github.io/AID/
- **NWPU-RESISC45**: https://gcheng-nwpu.github.io/
- **NAIP**: public domain, Google Earth Engine collection `USDA/NAIP/DOQQ`. Section 8.1 of the notebook exports the 320 images (160 sites × 2 epochs) listed in `naip_sites.csv`.

The original folder structure of AID and NWPU-RESISC45 can be kept; images are located by file name.

## Experimental Environment

The recorded experimental sessions were executed on an NVIDIA
Tesla T4 GPU using Python 3.13.16, PyTorch 2.14.1, CUDA 13.0,
and cuDNN 9.28.0.

The original runtime environment logs are provided in
`environment.jsonl`, while the required software dependencies
are listed in `requirements.txt`.

## Usage

1. Install the requirements (`pip install -r requirements.txt`).
2. Set the paths in Section 2 of the notebook.
3. Run the notebook from top to bottom. Every finished run is stored in `*_runs.csv` and skipped on re-execution, so interrupted sessions can be resumed.
4. For the training-budget sensitivity analysis, set `TEMPORAL_CONFIG` in Section 8.3 to `sens_30ep` and `sens_30ep_lr1e4` and re-run Sections 8.3–9.

## Citation

```
@article{doukas2026robustness,
  author  = {Doukas, Ilias and Temenos, Anastasios and Doulamis, Anastasios and Doulamis, Nikolaos and Kalogeras, Dimitris},
  title   = {Assessing the Robustness of {CNNs}, Vision Transformers, and Hybrid Models for Critical Infrastructure Scene Classification Under Dataset, Label-Space, and Temporal Shifts},
  journal = {Sensors},
  year    = {2026},
  doi     = {[TBA]}
}
```

## License

Code: MIT License (see `LICENSE`). The NAIP site metadata and data splits are released under CC BY 4.0. AID, NWPU-RESISC45 and NAIP are subject to the terms of their providers.
