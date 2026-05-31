# YOLOv12 Results

## Overview
This folder contains experiments and exports for YOLOv12 Nano object detection used by the assistive navigation system.

## Purpose in system
Provide object detection artifacts and evaluation results that can be combined with turn prediction in downstream applications.

## Contents
- [yolo12.py](yolo12.py) - main detection script
- [yolo12.ipynb](yolo12.ipynb) - notebook workflow
- [metadata.yaml](metadata.yaml) - model metadata
- [yolov12n.pt](yolov12n.pt) - pretrained weights
- [yolov12n.onnx](yolov12n.onnx) - exported ONNX model
- [yolov12n_saved_model/](yolov12n_saved_model/) - TensorFlow SavedModel export

## How to use
1. Install YOLOv12 dependencies in your environment.
2. Run the script in [yolo12.py](yolo12.py) and set input paths inside the file.
3. Use the notebook for exploration if needed.

## Inputs and outputs
- Inputs: images, videos, or webcam streams configured in the script.
- Outputs: annotated detections and exported model files.

## Related docs
- [README.md](../README.md)
- [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md)
