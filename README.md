# CS 268 | Predicting 5G handovers across cities

Arya Kulkarni and Sathya Kumaraguru

We added 20 signal-gap features to a 17-input LSTM to predict handovers one second ahead in a different city.

## Setup

Open each notebook in a fresh Google Colab runtime and run its cells in order. Use Python 3.11+ with TensorFlow/Keras, NumPy, pandas, scikit-learn, Matplotlib and seaborn. A GPU speeds up training. D requires an NVIDIA GPU.

The notebooks download [Hassan et al.’s data](https://github.com/SIGCOMM22-5GMobility/artifact/tree/c612c6fe8ba48edd2038726b47d656266bdb9092). D1 is Boston and D2 is Chicago. Check that the revision printed by A and B starts with `c612c6f`.

## Run order

- **A** replays recorded reports and tests the original baselines.
- **B** trains the 37-input models and tests both cities and individual bands.
- **C** trains the 17-input models and checks that the test windows match B’s.
- **D** tunes a separate model for each city.

Run B before C and save `CS268_Sathya_results.zip` from B. Upload it when C prompts you. A and D can run independently.

## Results

Notebook outputs are stripped. Recorded scores are in `results/`. Start with [paired_comparison.csv](results/C/paired_comparison.csv) for F1 and [paired_handovers.csv](results/C/paired_handovers.csv) for warning times. Only events both models detected enter the timing comparison.
