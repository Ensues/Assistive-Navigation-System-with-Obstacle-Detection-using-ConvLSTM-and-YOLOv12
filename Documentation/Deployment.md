# Deployment

## Overview
This is the single, general deployment guide for eluSEEdate.

## Purpose in system
Provide a concise, end-to-end checklist to move from trained models to mobile app testing.

## Deployment flow
1. Train or update ConvLSTM weights in [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md).
2. Export models to mobile-friendly formats (ONNX or TFLite).
3. Package model artifacts in the [Mobile App/](../Mobile%20App/) folder.
4. Run the app for on-device validation.

## Inputs and outputs
- Inputs: trained weights, model configs, and preprocessing specs.
- Outputs: packaged model files and a working mobile build.

## Related docs
- [README.md](../README.md)
- [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md)
- [Mobile App/README.md](../Mobile%20App/README.md)
