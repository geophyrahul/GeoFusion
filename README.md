# GeoFusion

**Multimodal deep learning for AI-driven coal quality (GCV) estimation from wireline logs and 3D seismic data.**

GeoFusion fuses wireline geophysical logs (density, resistivity, gamma-ray, sonic) with 3D post-stack seismic volumes to estimate coal quality parameters — principally Gross Calorific Value (GCV) — continuously along and between boreholes. The project was developed for **Bhoomathon 2026**, the national-level mathematical geoscience hackathon organised by the IAMG-IITB Student Chapter, Department of Earth Sciences, IIT Bombay.

> **Publication status:** A manuscript describing this work is currently under review.

## Motivation

Coal quality is conventionally assessed through laboratory proximate analysis of core samples — accurate, but sparse, slow, and expensive to acquire. GCV, the key economic and regulatory grading parameter under India's ISP 2022 norms, must currently be interpolated between boreholes using geostatistics, which struggles with the structural heterogeneity of Indian coal seams. GeoFusion asks whether a deep learning model trained on wireline logs — and extended laterally with 3D seismic — can estimate GCV directly and continuously, reducing dependence on both lab analysis and pure spatial interpolation.

## Approach

The pipeline has three stages:

1. **Seismic-to-well tie** — a synthetic seismogram is generated from well-log-derived acoustic impedance and compared against the real trace extracted from the SEG-Y volume at the borehole location. A learned (CNN) branch is trained to reproduce this physics-based tie, validating that the network has implicitly learned the wavelet/reflectivity relationship without explicit physical supervision (`Task_1/seismictowelltie.ipynb`).
2. **Multimodal architecture search** — a well-log MLP branch and a seismic CNN branch are fused and compared across model families (linear regression, Random Forest, XGBoost, 1D-CNN, hybrid CNN-LSTM) for predicting the proximate parameters (ash, moisture, volatile matter, fixed carbon) and GCV (`Task_1/multi_model.ipynb`).
3. **Final GCV prediction pipeline** — data cleaning, multimodal dataset construction, training, and evaluation for the selected architecture, reported against held-out well data (`Task_1/file.ipynb` for the physics-informed model, `Task_1/hhhh.ipynb` for the DL + physics fusion).

## Notebook outputs

Figures below are saved outputs from the working notebooks in `Task_1/`, copied unchanged into `results/figures/`.

**Seismic-to-well tie** (`Task_1/seismictowelltie.ipynb`): the well trace and synthetic overlaid on the Final PSDM stack, and the DL tie over the first 600 samples.

| PSDM stack, TD_39 | DL tie, first 600 samples |
|---|---|
| ![Well tie on PSDM TD_39](results/figures/well_tie_psdm_td39.png) | ![Well tie, 600 samples](results/figures/well_tie_600_samples.png) |

**Multimodal GCV model** (`Task_1/multi_model.ipynb`): training loss over 80 epochs, and predicted vs. true GCV.

| Training loss | True vs. predicted GCV |
|---|---|
| ![Training loss](results/figures/multimodal_training_loss.png) | ![True vs predicted GCV](results/figures/multimodal_true_vs_pred_gcv.png) |

**Physics-informed and fused prediction** (`Task_1/file.ipynb`, `Task_1/hhhh.ipynb`): the notebooks print MAE 221.51 for the DL model vs. 1229.67 for the physics model (`file.ipynb`), and MAE 201.85 for the DL + physics fusion (`hhhh.ipynb`).

| Physics vs. DL prediction | DL + physics fusion vs. true |
|---|---|
| ![Physics vs DL prediction](results/figures/physics_vs_dl_prediction.png) | ![Fusion prediction](results/figures/fusion_prediction_vs_true.png) |

| Training and test loss (Smooth L1 / Huber) | Well-22 correlation heatmap |
|---|---|
| ![Final train/test loss](results/figures/final_train_test_loss.png) | ![Well-22 correlation heatmap](results/figures/well22_correlation_heatmap.png) |

The Results table below uses the figures reported in the Bhoomathon 2026 technical report, which is not included in this repository. The MAE values printed in the notebooks above come from different runs and do not match that table.

## Results

Cross-validated performance on the held-out test well (Well-22) for GCV prediction:

| Model                  | RMSE (kcal/kg) | MAE (kcal/kg) | R²   | ISP Grade Accuracy |
|-------------------------|:---:|:---:|:---:|:---:|
| Multiple Linear Regression | 312 | 248 | 0.71 | 58.3% |
| Random Forest           | 198 | 161 | 0.86 | 74.1% |
| XGBoost                  | 187 | 149 | 0.88 | 76.8% |
| 1D-CNN                   | 172 | 138 | 0.90 | 79.2% |
| **Hybrid CNN-LSTM (best)** | **148** | **118** | **0.93** | **83.6%** |

- Bulk density is the single strongest predictor of ash content (Pearson r = 0.87), and the density–ash–GCV triangle (|r| ≥ 0.93) is the dominant physical signal exploited by the model.
- The learned seismic branch achieves a normalized cross-correlation of 0.81 with the real seismic trace, versus 0.84 for the physics-based synthetic — within 3.6% of classical wavelet-based well ties.
- Fusing well-log predictions with 3D seismic acoustic impedance via co-kriging reduces interwell kriging variance by 28% relative to borehole-only interpolation.

Full methodology, statistical analysis, and discussion of limitations are in the Bhoomathon 2026 technical report (not included here). The follow-up research code is documented in [`paper_work/README.md`](paper_work/README.md).

## Repository structure

```
GeoFusion/
├── Task_1/                                  # hackathon notebooks and derived outputs
│   ├── seismictowelltie.ipynb               # physics-based vs. learned well-to-seismic tie
│   ├── multi_model.ipynb                    # multimodal GCV model (log branch + seismic branch)
│   ├── file.ipynb                           # physics-informed vs. DL GCV prediction
│   ├── hhhh.ipynb                           # DL + physics fusion prediction
│   ├── regression.ipynb                     # regression experiments (file is empty in this repo)
│   ├── clean_coal_dataset.csv               # cleaned coal-quality dataset
│   ├── coal_quality_predictions.csv         # model predictions
│   ├── correlation_matrix.xlsx              # log / quality correlation matrix
│   ├── well22_correlation_matrix.xlsx       # Well-22 correlation matrix
│   └── well_tie_correlation.xlsx            # well-tie correlation values
├── results/figures/                         # figures saved from the Task_1 notebooks
├── paper_work/                              # follow-up research code: GeoFusionNet (own README)
│   ├── src/geofusionnet/                    # data pipeline, models, losses, train/evaluate
│   ├── notebooks/                           # well-tie demo and real-data validation
│   ├── configs/default.yaml
│   ├── scripts/inspect_data.py
│   └── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## `paper_work/` — GeoFusionNet

`paper_work/` holds a separate, package-style implementation (`geofusionnet`) of a multimodal seismic-to-well-tie model: a Seismic Transformer fused with a Well-Log Temporal Transformer through cross-attention, trained with multi-task heads (Vp, density, P-impedance) and a physics-informed consistency loss `P-impedance = density × Vp`. It uses real checkshot surveys for depth-to-time calibration and well-top stratigraphy as an extra input. See [`paper_work/README.md`](paper_work/README.md) for the architecture, data pipeline, corrections to the original task spec, and run instructions.

## Data availability

The wireline logs (LAS, checkshot, lab-calibrated Excel files) and 3D SEG-Y seismic volumes used in this project were provided by the IAMG-IITB Student Chapter as part of the Bhoomathon 2026 dataset and are **not redistributed in this repository**. Notebooks expect the original directory layout under a sibling `../data/BHOOMATHON_data/` folder (`Wells/`, `Seismic/PSDM/`, `Seismic/PSTM/`); paths in the notebooks are relative placeholders and will need to point at your own copy of the dataset to re-run end to end. Derived, non-proprietary outputs (correlation matrices, predictions, figures) are included under `Task_1/` and `results/figures/`.

## Running the notebooks

```bash
pip install -r paper_work/requirements.txt
jupyter lab Task_1/                 # hackathon notebooks
jupyter lab paper_work/notebooks/   # GeoFusionNet demos
```

The `Task_1/` notebooks have no separate requirements file. `paper_work/requirements.txt` (PyTorch, NumPy, pandas, SciPy, scikit-learn, Matplotlib, segyio, lasio, PyYAML) covers most of what they need. Install `xgboost` and `openpyxl` as well if a notebook asks for them.

## Team

Developed for Bhoomathon 2026 by Shobhit Mishra (IIT Bombay), Aakash R Nair (IIT Bombay), Priyanshu Sharma (IIT Madras), and Rahul Sharma (Kurukshetra University).

## License

Released under the terms of the [LICENSE](LICENSE) file in this repository. The underlying wireline and seismic datasets remain the property of their original providers and are governed by the Bhoomathon 2026 data-use terms.
