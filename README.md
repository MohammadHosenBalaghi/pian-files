# PainMonit Dataset Preparation

Notebooks for preparing public physiological-signal data for automated pain-recognition experiments.

- **Data source:** [The PainMonit Database](https://figshare.com/articles/dataset/The_PainMonit_Database_An_Experimental_and_Clinical_Physiological_Signal_Dataset_for_Automated_Pain_Recognition/26965159), which includes experimental (PMED) and clinical (PMCD) datasets.
- **Start here:** [`1_read_dataset.ipynb`](1_read_dataset.ipynb) contains the data-reading workflow, including missing-value checks and normalization. Review the notebook's paths and preprocessing choices before using it.
- **Related model code:** [PyTorch baselines for physiological time series](https://github.com/MohammadHosenBalaghi/cnn_lstm_signall-pain-).

This repository is the data-preparation part of the project. It is not the original dataset or the full experimental evaluation.
