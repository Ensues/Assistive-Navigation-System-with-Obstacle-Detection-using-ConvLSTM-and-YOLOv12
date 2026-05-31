# Data Lineage Maps

## Overview
Shows how data moves through eluSEEdate from capture to deployment.

## Lineage map
```mermaid
flowchart TD
    A[Raw walking videos] --> B[Data Preparation: rescale and segment]
    B --> C[Data Preparation: visual odometry labeling]
    C --> D[Data Preparation: outlier removal and balancing]
    D --> E[Data Preparation: clean to 128x128 at 10 FPS]
    E --> F[Data Preparation: augment clips]

    F --> G[ConvLSTM Results: train model]
    G --> H[ConvLSTM Results: weights and metrics]
    H --> I[Mobile App: package model artifacts]
    I --> J[Mobile App: on-device inference]

    A --> K[YOLOv12 Results: train and export]
    K --> L[YOLOv12 Results: detection artifacts]
```

## Inputs and outputs
- Inputs: raw videos, calibration files, and labeling parameters.
- Outputs: labeled datasets, trained models, and mobile-ready artifacts.

## Related docs
- [README.md](../README.md)
- [Data Dictionary.md](Data%20Dictionary.md)
- [Data Preparation/README.md](../Data%20Preparation/README.md)
- [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md)
- [YOLOv12 Results/README.md](../YOLOv12%20Results/README.md)
