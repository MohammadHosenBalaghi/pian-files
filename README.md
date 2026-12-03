# PainMonit Data Preparation

This repository collects exploratory preprocessing notebooks for automated pain recognition using the [PainMonit Database](https://figshare.com/articles/dataset/The_PainMonit_Database_An_Experimental_and_Clinical_Physiological_Signal_Dataset_for_Automated_Pain_Recognition/26965159). The original dataset includes experimental (PMED) and clinical (PMCD) recordings. Use the original dataset page for access, citation, and use conditions.

## Notebook map

| Notebook | Topic |
| --- | --- |
| [`1_read_dataset.ipynb`](1_read_dataset.ipynb) | Inspect input signals, missing values and normalization |
| [`2_get_label_pain.ipynb`](2_get_label_pain.ipynb) | Explore pain labels |
| [`3_Create_dataset.ipynb`](3_Create_dataset.ipynb) | Assemble model inputs |
| [`3_1_dataloader.ipynb`](3_1_dataloader.ipynb) | Explore data loading for training |
| [`4_window_data.ipynb`](4_window_data.ipynb) | Explore segmentation into time windows |

The map describes the notebooks; it is not a guaranteed execution order. Some paths are specific to the original environment. Inspect them before running, and keep participant-level training and evaluation data separate.

## Related work

- [PyTorch models for physiological time series](https://github.com/MohammadHosenBalaghi/cnn_lstm_signall-pain-)
- [Original PainMonit study](https://doi.org/10.1038/s41597-024-03878-w)

This repository is the data-preparation part of the work, not a redistribution of the source dataset or a complete thesis reproduction package.
