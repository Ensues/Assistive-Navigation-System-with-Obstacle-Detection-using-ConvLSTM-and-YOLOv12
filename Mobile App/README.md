# Mobile App

## Overview
This folder contains the runnable Expo app along with mobile deployment documentation and assets.

## Purpose in system
Provide the mobile client that runs on-device inference and serves as the deployment target for model artifacts.

## Contents
- [README.md](README.md) - this file
- [App.tsx](App.tsx) - app entry point
- [src/](src/) - screens, services, and utilities
- [app.json](app.json) - Expo configuration
- [package.json](package.json) - dependencies and scripts
- [assets/](assets/) - model files and app assets
- [INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md) - setup and run instructions
- [MODEL_CONVERSION_GUIDE.md](MODEL_CONVERSION_GUIDE.md) - model export notes
- [ConvLSTM Results/mobile_app/README.md](../ConvLSTM%20Results/mobile_app/README.md) - Python preprocessing module used by the app

## How to use
1. Follow [INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md) to run the app.
2. Use [MODEL_CONVERSION_GUIDE.md](MODEL_CONVERSION_GUIDE.md) when preparing model artifacts.
3. If you need preprocessing details, read [ConvLSTM Results/mobile_app/README.md](../ConvLSTM%20Results/mobile_app/README.md).

## Inputs and outputs
- Inputs: mobile-ready model files and preprocessing requirements.
- Outputs: app builds, deployment notes, and distribution artifacts.

## Related docs
- [README.md](../README.md)
- [ConvLSTM Results/README.md](../ConvLSTM%20Results/README.md)
