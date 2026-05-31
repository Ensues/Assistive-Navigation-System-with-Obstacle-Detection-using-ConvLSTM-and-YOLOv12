# Visual Odometry Labeler (GUI)

## Overview
This tool provides a GUI-based monocular visual odometry workflow for labeling turn direction from camera footage.

## Purpose in system
Generate label CSV files for the training dataset when manual inspection is needed.

## Contents
- [monocular video odometry.py](monocular%20video%20odometry.py) - main labeling script

## How to use
1. Place video files and camera calibration data in your dataset folder.
2. Run the script in [monocular video odometry.py](monocular%20video%20odometry.py) from this directory.
3. Review the live GUI output and export labels.

## Inputs and outputs
- Inputs: raw videos and a calibration file.
- Outputs: label CSV files and optional visualization artifacts.

## Related docs
- [README.md](../../README.md)
- [Data Preparation/README.md](../README.md)