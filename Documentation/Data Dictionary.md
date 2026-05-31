# Data Dictionary

## Overview
This document catalogs the primary datasets and artifacts used by eluSEEdate.

## Purpose in system
Provide a single reference for data objects, their locations, and intended use.

## Data assets

### Raw capture data
- Name: Raw walking videos
- Location: Data capture folders outside the repo or staging locations
- Format: MP4 or compatible video format
- Purpose: Source footage for labeling and training

### Calibration data
- Name: Camera calibration file
- Location: Data preparation datasets, typically calib.txt alongside videos
- Format: Text file with projection matrix values
- Purpose: Required for visual odometry labeling

### Segmented clips
- Name: Segmented 3-second clips
- Location: Data Preparation/video preparation outputs
- Format: MP4
- Purpose: Standardized clip inputs for labeling and training

### Label CSV files
- Name: Turn labels
- Location: Data Preparation/labeler outputs
- Format: CSV
- Key fields: label_id (0 front, 1 left, 2 right)
- Purpose: Supervised labels for ConvLSTM training

### Cleaned training clips
- Name: Cleaned 128x128 10 FPS clips
- Location: Data Preparation/video preparation outputs
- Format: MP4
- Purpose: Final training input format

### Augmented clips
- Name: Augmented video variants
- Location: Data Preparation/video preparation outputs
- Format: MP4
- Purpose: Increase dataset diversity

### ConvLSTM training cache
- Name: Cached frame tensors
- Location: ConvLSTM Results cache outputs
- Format: NPY
- Purpose: Speed up training by avoiding repeated decoding

### ConvLSTM model weights
- Name: Trained weights
- Location: ConvLSTM Results outputs
- Format: PTH
- Purpose: Inference and export pipeline

### YOLOv12 model weights
- Name: Object detection weights
- Location: YOLOv12 Results
- Format: PT
- Purpose: Object detection inference

### YOLO exports
- Name: Exported detection models
- Location: YOLOv12 Results
- Format: ONNX, TensorFlow SavedModel
- Purpose: Deployment and interoperability

### Mobile model artifacts
- Name: TFLite or ONNX models
- Location: Mobile App folder (assets/model when present)
- Format: TFLite, ONNX
- Purpose: On-device inference

### Mobile app configuration
- Name: Expo app configuration
- Location: Mobile App/app.json
- Format: JSON
- Purpose: App metadata, build settings, and plugins

### Mobile app source
- Name: App entry point and services
- Location: Mobile App/App.tsx and Mobile App/src
- Format: TypeScript
- Purpose: Camera capture, preprocessing, and inference UI

## Related docs
- [README.md](../README.md)
- [Data Preparation/README.md](../Data%20Preparation/README.md)
- [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md)
- [YOLOv12 Results/README.md](../YOLOv12%20Results/README.md)
