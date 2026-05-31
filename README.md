# eluSEEdate

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-ConvLSTM-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Array%20Ops-013243?style=for-the-badge&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Video%20IO-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-Model%20Export-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-Mobile%20Inference-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv12-Object%20Detection-111111?style=for-the-badge&logo=github&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-Mobile%20App-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-Mobile%20UI-61DAFB?style=for-the-badge&logo=react&logoColor=0A0A0A)
![TypeScript](https://img.shields.io/badge/TypeScript-App%20Code-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Tooling-339933?style=for-the-badge&logo=node.js&logoColor=white)

## Overview
eluSEEdate combines data labeling, object detection, turn prediction, and mobile deployment into a single, unified codebase for assistive navigation.

## Purpose in system
Provide an end-to-end pipeline that turns raw walking videos into trained models and a runnable mobile app for real-time guidance.

## Highlights
- End-to-end pipeline from raw walking video to on-device guidance.
- ConvLSTM turn prediction paired with YOLOv12 object detection.
- Mobile app target with on-device inference and deployable artifacts.
- Modular folders for data prep, training, and deployment.

## Project flow
```mermaid
flowchart TD
	A[Raw walking videos] --> B[Data Preparation]
	B --> C[ConvLSTM Results: train turn prediction]
	B --> D[YOLOv12 Results: train object detection]
	C --> E[Mobile App: package models]
	D --> E
```

## Contents
- [Data Preparation/README.md](Data%20Preparation/README.md) - video processing and labeling pipeline
- [YOLOv12 Results/README.md](YOLOv12%20Results/README.md) - object detection experiments and exports
- [ConvLSTM Results/README.md](ConvLSTM%20Results/README.md) - turn prediction model training and tools
- [Mobile App/README.md](Mobile%20App/README.md) - mobile app integration and packaging entry point
- [Documentation/README.md](Documentation/README.md) - consolidated notes and references

## How to use
1. Read the component README that matches your task.
2. Prepare data in [Data Preparation/README.md](Data%20Preparation/README.md).
3. Train the ConvLSTM model in [ConvLSTM Results/README.md](ConvLSTM%20Results/README.md).
4. Run object detection work in [YOLOv12 Results/README.md](YOLOv12%20Results/README.md).
5. Deploy or test the app using [Mobile App/README.md](Mobile%20App/README.md).

## Run the demo
1. Open [Mobile App/README.md](Mobile%20App/README.md).
2. Follow the setup steps to run the Expo app.
3. Use the device build workflow for on-device inference.

## Inputs and outputs
- Inputs: raw walking videos and calibration data from your capture setup.
- Outputs: labeled datasets, trained ConvLSTM weights, YOLO exports, and mobile-ready artifacts.

## Related docs
- [Mobile App/README.md](Mobile%20App/README.md) - mobile app entry point
- [ConvLSTM Results/mobile_app/README.md](ConvLSTM%20Results/mobile_app/README.md) - mobile preprocessing API