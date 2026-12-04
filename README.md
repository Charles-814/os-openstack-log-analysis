# OpenStack System Log Analysis — Operating Systems Final Project

This repository contains the reproducible data-processing pipeline, visualization scripts, quantitative outputs, and technical report website for our Operating Systems final project. Using real-world **OpenStack** system logs collected on CloudLab, we investigate normal operating behavior versus failure-injection scenarios, evaluate heuristic anomaly detection against ground-truth labels, and interpret our findings through core operating-system concepts.

- **Public Technical Report Website**: `https://<your-username>.github.io/<your-repo-name>/` *(Update with your live GitHub Pages URL after deployment)*

## 1. Dataset Provenance & Access
In accordance with dataset licensing and project guidelines, raw log files are **not** redistributed in this repository. Please retrieve the authoritative dataset directly from the official sources:
- **Loghub GitHub Repository**: https://github.com/logpai/loghub/tree/master/OpenStack
- **Zenodo Full Dataset Archive (`OpenStack.tar.gz`)**: https://zenodo.org/records/8196385

## 2. Repository Structure
```text
.
├── index.html                   # 7-section public technical report (GitHub Pages entry point)
├── run_openstack_analysis.py    # End-to-end log parser, activity analyzer, anomaly detector & SVG plotter
├── requirements.txt             # Environment & dependency specification
├── README.md                    # Project overview and reproducibility instructions
├── data/                        # (Ignored by .gitignore) Local directory for extracted OpenStack logs
└── outputs/                     # Generated SVG figures, CSV summary tables, and report_summary.md