# Dataset and Reproduction Instructions

## Source Dataset

Sleep-EDF Expanded (PhysioNet):
https://physionet.org/content/sleep-edfx/1.0.0/

This project uses one matched recording pair:

- SC4001E0-PSG.edf
- SC4001EC-Hypnogram.edf

The recordings are not included in this repository.

## Directory Setup

Download the two EDF files and place them in:

    data/raw/

Expected structure:

    data/
    ├── raw/
    │   ├── SC4001E0-PSG.edf
    │   └── SC4001EC-Hypnogram.edf
    └── preprocessed/

## Reproduction Pipeline

Run the notebooks in this order:

1. `notebooks/01_data_extraction.ipynb`
   - Reads the PSG and hypnogram EDF files.
   - Extracts EEG epochs and corresponding sleep-stage labels.
   - Saves `processed_dataset.npz` under `data/preprocessed/`.

2. `notebooks/02_preprocessing.ipynb`
   - Loads the extracted dataset.
   - Selects the sleep episode and constructs temporally separated partitions.
   - Fits normalization parameters on training data only.
   - Saves `sleep_epoch_data.npz` under `data/preprocessed/`.

3. `notebooks/03_model_development.ipynb`
   - Trains the MLP, Vanilla RNN, LSTM, and GRU.
   - Evaluates the models and performs additional analyses.

## Data Availability

The `.npz` files and original EDF recordings are excluded from Git tracking because they are generated or downloaded data files.

Run the pipeline above to regenerate them.
