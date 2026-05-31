# ConvLSTM Turn Prediction

## Overview
This folder contains the ConvLSTM model, training pipeline, and experiments for turn prediction from short walking video clips.

## Purpose in system
Provide the turn prediction model that converts 3-second video clips into Front, Left, or Right decisions for assistive navigation.

## Contents
- [train.py](train.py) - training entry point
- [tester.py](tester.py) - evaluation entry point
- [dataset.py](dataset.py) - dataset loader
- [utils.py](utils.py) - configuration and constants
- [models/conv_lstm_classifier.py](models/conv_lstm_classifier.py) - ConvLSTM architecture
- [mobile_app/README.md](mobile_app/README.md) - mobile preprocessing module
- [notebooks/prototype_12.ipynb](notebooks/prototype_12.ipynb) - final ConvLSTM prototype notebook

## How to use
1. Prepare labeled data with [Data Preparation/README.md](../Data%20Preparation/README.md).
2. Update paths in [utils.py](utils.py) and confirm clip format.
3. Run training via [train.py](train.py).
4. Run evaluation via [tester.py](tester.py).

## Inputs and outputs
- Inputs: 3-second clips at 10 FPS with matching label CSV files.
- Outputs: model weights, evaluation metrics, and experiment artifacts.

## Related docs
- [README.md](../README.md)
- [Data Preparation/README.md](../Data%20Preparation/README.md)
- [YOLOv12 Results/README.md](../YOLOv12%20Results/README.md)


