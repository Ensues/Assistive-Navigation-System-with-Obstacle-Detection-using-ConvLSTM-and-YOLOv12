# Data Preparation

## Overview
This folder contains the pipeline for preparing raw videos, generating labels, and producing training-ready clips.

## Purpose in system
Turn raw recordings into standardized clips and labels used by the ConvLSTM model.

## Contents
- [video preparation/](video%20preparation/) - rescaling, segmentation, cleaning, and augmentation
- [labeler/](labeler/) - monocular visual odometry labelers
- [balancer/balancer.py](balancer/balancer.py) - class balancing utility

## How to use
1. Standardize and segment videos with scripts in [video preparation/](video%20preparation/).
2. Generate labels using the tools in [labeler/](labeler/).
3. Balance and clean the dataset with [balancer/balancer.py](balancer/balancer.py).

## Inputs and outputs
- Inputs: raw video recordings and a camera calibration file.
- Outputs: cleaned clips and label CSV files for training.

## Related docs
- [README.md](../README.md)
- [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md)
