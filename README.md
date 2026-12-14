# CS 268 | Predicting 5G handovers across cities

Arya Kulkarni and Sathya Kumaraguru

We added 20 signal-gap features to a 17-input LSTM to predict handovers one second ahead in a different city.

## Setup

Open each notebook in a fresh Google Colab runtime and run its cells in order. Use Python 3.11+ with TensorFlow/Keras, NumPy, pandas, scikit-learn, Matplotlib and seaborn. A, B and C can run on CPU. D requires an NVIDIA GPU.

The notebooks download [Hassan et al.’s data](https://github.com/SIGCOMM22-5GMobility/artifact/tree/c612c6fe8ba48edd2038726b47d656266bdb9092). D1 is Boston and D2 is Chicago. Check that the revision printed by A and B starts with `c612c6f`.

## Run order

- **A** replays recorded reports and tests the original baselines.
- **B** trains the 37-input models and tests both cities and individual bands.
- **C** trains the 17-input models and checks that the test windows match B’s.
- **D** tunes a separate model for each city.

Run B before C and save `CS268_Sathya_results.zip` from B. Upload it when C prompts you. A and D can run independently.

## Results

Notebook outputs are stripped. Recorded scores are in `results/`. Start with [paired_comparison.csv](results/C/paired_comparison.csv) for F1 and [paired_handovers.csv](results/C/paired_handovers.csv) for warning times. Only events both models detected enter the timing comparison.

- `results/A/` holds the Prognos replay and same-city baselines.
- `results/B/` holds transfer, same-city and band tests with 37 inputs.
- `results/C/` holds the 17-input baseline, matched windows and paired events.
- `results/D/` holds validation and held-out scores for tuning.

## What you should see

| Measure by test city | Boston | Chicago | Source |
| --- | --- | --- | --- |
| Cross-city F1, 17 → 37 inputs | 0.078 → 0.237 | 0.104 → 0.341 | [results/C/paired_comparison.csv](results/C/paired_comparison.csv) |
| Same-city F1, 37 inputs | 0.471 | 0.341 | [results/B/matched_controls.csv](results/B/matched_controls.csv) |
| Median warning gain | 0 ms (4 events) | +250 ms (38 events) | [results/C/paired_handovers.csv](results/C/paired_handovers.csv) |
| Prognos response F1, LTE / NR | 0.919 / 0.922 | 0.903 / 0.906 | [results/A/prognos.csv](results/A/prognos.csv) |

Cross-city models train in the other city. The replay uses recorded reports, so it cannot measure the full system’s warning time.

The all-band fits took 250 and 371 seconds in B and 644 and 1,774 seconds in C (Boston first). These are training times from the saved JSON files. New runs can vary.

[Hassan et al., SIGCOMM 2022](https://doi.org/10.1145/3544216.3544217) · [Watch the 44-second demo](https://drive.google.com/file/d/1fhFXEbsBYkg_chtSs0nZ8xFJguA2I5kV/view?usp=drive_link)
