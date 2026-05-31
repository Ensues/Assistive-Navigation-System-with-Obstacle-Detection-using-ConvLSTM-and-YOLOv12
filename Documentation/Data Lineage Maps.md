# Data Lineage Maps

## Overview
Shows how data moves through eluSEEdate from capture to deployment.

## Lineage map
```mermaid
flowchart TD
    A[Raw road videos] --> B[Rescale and segment]
    B --> C[Monocular visual odometry labeling]
    C --> D[Outlier removal and balancing]
    D --> E[Clean to 128x128 at 10 FPS]
    E --> F[Augment clips]
    F --> G[Train ConvLSTM]
    G --> H[ConvLSTM weights]
    H --> I[Mobile export and packaging]

    A --> J[YOLOv12 training and export]
    J --> K[Detection model artifacts]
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
