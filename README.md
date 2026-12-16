# Trained Baselines, Zero-Shot Foundation Models, and Self-Refined LLMs for Communication Traffic Forecasting

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25304942.svg)](https://doi.org/10.5281/zenodo.25304942)

This repository is the experimental record for the paper of the same title. It
contains one notebook that loads three public telecom datasets, runs seven
forecasters under a shared protocol, and regenerates every table and figure in
the paper, together with an archive of the stored per-window predictions.

## What is compared

Seven forecasters, from three method classes, are evaluated at horizons
t+1 and t+24 with a lookback of 32 samples:

| Model | Class | Training regime |
|---|---|---|
| Persistence | Naive | None |
| ARIMA | Classical statistics | Fitted per dataset |
| XGBoost | Gradient-boosted trees | Fitted per dataset |
| LSTM | Recurrent neural network | Fitted per dataset |
| Chronos-2 | Time-series foundation model | Zero-shot |
| TimesFM 2.5 | Time-series foundation model | Zero-shot |
| TrafficLLM (Llama 3 8B) | Prompted general-purpose LLM | Few-shot, self-refined demonstrations |

TrafficLLM is an independent reimplementation of Hu et al.,
[arXiv:2408.10390](https://arxiv.org/abs/2408.10390), written from the paper's
description because no reference code is available.

## Headline results

MASE on the full 1,000-window evaluation budget. Lower is better, and the
persistence row, not 1.0, is the bar to clear.

| Model | NYU-METS t+1 | NYU-METS t+24 | Irish 5G t+1 | Irish 5G t+24 | Campus QoS t+1 | Campus QoS t+24 |
|---|---|---|---|---|---|---|
| Persistence | 0.873 | 1.118 | 1.044 | 1.887 | 0.955 | 0.744 |
| LSTM | 0.919 | 0.993 | 0.887 | 1.709 | 0.383 | 0.471 |
| ARIMA | 1.213 | 1.516 | 2.482 | 2.930 | 0.545 | 0.619 |
| XGBoost | 0.889 | 0.970 | **0.798** | **1.606** | **0.316** | **0.427** |
| Chronos-2 | **0.664** | **0.643** | 0.800 | 1.621 | 0.425 | 0.494 |
| TimesFM | 0.700 | 0.645 | 0.888 | 1.642 | 0.440 | 0.496 |

TrafficLLM is scored on 200 of those windows, against which every baseline is
re-scored. There it leads NYU-METS at t+1 (0.571 against 0.649 for TimesFM) and
is worse than persistence on Irish 5G at both horizons (1.932 and 2.528). The
notebook and the paper report the full shared-window table.

## Reproducing the results

Requirements: Python 3.10 or later, Jupyter, and roughly 140 MB of free space
for the datasets.

With conda:

```bash
git clone https://github.com/charbelB7/llm-traffic-forecasting.git
cd llm-traffic-forecasting
conda env create -f environment.yml
conda activate llm-traffic-forecasting
jupyter notebook traffic_forecasting.ipynb
```

With pip, replace the two conda lines with `pip install -r requirements.txt`.

The NYU-METS archives are RAR files. On Windows 10 and later and on macOS,
the built-in `tar` reads them. On Linux, install `unrar`. On Windows, launch
Jupyter from a normal or Anaconda prompt rather than from Git Bash, whose GNU
`tar` cannot read RAR and hides the Windows one.

Run all cells. The notebook starts in `RUN_MODE = "cached"`. It downloads the
datasets from their primary sources and rebuilds every table and figure from
`artifacts.zip`, without training any model or contacting any language model.
This takes a few minutes. The provenance cell re-hashes the source code of each
model function and checks it against the fingerprint stored with each result;
it should report `Provenance audit: 36 match`.

Setting `RUN_MODE = "full"` recomputes everything: the 36 baseline experiments,
foundation-model inference, and the TrafficLLM sweep through a local Ollama
server. That takes many hours and needs the extra packages in
`requirements-full.txt`, which in turn need a Python version that TensorFlow
supports. The run can be resumed across sessions; section 9 of the notebook
describes the procedure.

## Repository layout

| Path | Contents |
|---|---|
| `traffic_forecasting.ipynb` | Data loading, models, evaluation, figures, and discussion |
| `artifacts.zip` | Metric rows, per-window predictions for every model, provenance fingerprints, and the full TrafficLLM session transcript |
| `requirements.txt` | Packages for cached replay |
| `requirements-full.txt` | Additional packages for full regeneration |

## Datasets

The datasets are not redistributed here. The notebook downloads them from
their original sources, and each remains under its own license.

| Dataset | Signal | Source |
|---|---|---|
| NYU-METS | LTE bandwidth, 1 Hz, New York City transit | <https://github.com/NYU-METS/Main> |
| Irish 5G | Commercial 5G downlink throughput, 1 Hz | <https://doi.org/10.5281/zenodo.3751194> |
| 5G Campus QoS | Packet capture aggregated into 11.079 ms throughput bins | <https://doi.org/10.5281/zenodo.13754300> |

## Citation

If you use this code or the stored results, please cite the paper. The
archived release is at <https://doi.org/10.5281/zenodo.25304942>; that DOI
always resolves to the latest version, and version 1.0 specifically is
<https://doi.org/10.5281/zenodo.25304943>. Citation metadata is in
`CITATION.cff`.

## Acknowledgments

The author thanks Di Wu for suggesting the initial direction of this work and
for feedback throughout.

## License

The code and the stored predictions are released under the MIT License; see
`LICENSE`. The observed values stored alongside the predictions in
`artifacts.zip` are excerpts of the source datasets and remain under those
datasets' licenses; see `NOTICE`.
