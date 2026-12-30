# Automated Sleep Stage Classification Using Recurrent Neural Networks

## Overview

An experimental comparison of recurrent neural network architectures for EEG-based sleep stage classification.

The task is to classify 30-second EEG epochs into five classes: Wake, N1, N2, N3, and REM. Sleep stages 3 and 4 are merged into N3.

Architectures evaluated:
- Multilayer Perceptron (MLP)
- Vanilla RNN
- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)

## Dataset

**Sleep-EDF Expanded:** https://physionet.org/content/sleep-edfx/1.0.0/

The experiment uses one matched PSG recording and hypnogram, with two EEG channels:
- EEG Fpz-Cz
- EEG Pz-Oz

Sampling frequency: 100 Hz  
Epoch duration: 30 seconds  
Samples per channel: 3,000  
Input shape: (batch_size, 3000, 2)

## Project Pipeline

Execute the notebooks in the following order:

1. `notebooks/01_data_extraction.ipynb`
   - Loads the PSG and hypnogram recordings.
   - Extracts EEG signals and sleep-stage labels.
   - Generates the intermediate epoch dataset.

2. `notebooks/02_preprocessing.ipynb`
   - Loads the extracted dataset.
   - Selects the sleep episode.
   - Creates temporally separated training, validation, and test partitions.
   - Performs training-set-based normalization.
   - Saves the final preprocessed dataset.

3. `notebooks/03_model_development.ipynb`
   - Implements and trains the four architectures.
   - Evaluates held-out test performance.
   - Performs sequence-length and gradient analyses.

## Data Partitioning

| Partition | Epochs |
|---|---:|
| Training | 391 |
| Validation | 150 |
| Testing | 120 |
| Excluded temporal gaps | 60 |

## Training Configuration

- Loss: Weighted Cross-Entropy
- Optimizer: Adam
- Initial learning rate: 0.001
- Batch size: 16
- Maximum epochs: 30
- Gradient clipping: 1.0
- Scheduler: ReduceLROnPlateau
- Early stopping patience: 6
- Model selection: Lowest validation loss

## Test Results

| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| MLP | 29.17% | 0.2462 | 0.2686 |
| Vanilla RNN | 30.00% | 0.1772 | 0.2733 |
| LSTM | 45.83% | 0.2781 | 0.3679 |
| GRU | 45.00% | **0.3632** | **0.4516** |

The GRU achieved the highest test macro F1 and weighted F1, while the LSTM achieved marginally higher accuracy.

## Additional Analysis

- Training and validation learning curves.
- Class-wise performance and confusion matrices.
- Inference-time sequence truncation.
- Input-gradient propagation analysis.

## Limitations

- Only one PSG recording is used; generalization across subjects is not established.
- The test partition contains 120 epochs.
- Sleep-episode selection uses hypnogram labels.
- Shorter-sequence experiments evaluate models trained on full 30-second epochs using truncated inputs.
- Gradient analysis measures input-gradient sensitivity on one test batch, not hidden-state gradients directly.

This is an experimental comparison, not a clinically validated sleep-staging system.

## Repository Structure

- `notebooks/`: Extraction, preprocessing, and model-development notebooks.
- `models/`: Trained model checkpoints.
- `data/`: Dataset instructions.
- `results/`: Evaluation metrics and figures.
- `report/`: Project report.

## Setup

Install dependencies:

    pip install -r requirements.txt

Obtain the original EDF recordings from PhysioNet. See `data/README.md` for instructions.

## Author

Academic project exploring sequential modelling and recurrent neural network architectures for EEG-based sleep stage classification.
