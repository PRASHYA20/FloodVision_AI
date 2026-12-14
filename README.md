FloodVision AI

Flood Detection and Segmentation Utilizing Sentinel-1 Synthetic Aperture Radar (SAR) Imagery

Project Overview:-

FloodVision AI is a deep learning project focused on detecting and segmenting flooded regions using Sentinel-1 Synthetic Aperture Radar (SAR) imagery.

The project uses VV and VH polarization channels to identify flooded areas through semantic segmentation.

Objectives

Detect flooded regions from satellite imagery.

Preprocess SAR imagery and ground-truth masks.

Develop a U-Net-based segmentation model.

Evaluate segmentation performance using IoU and Dice Score.

Dataset:-

Sen1Floods11

Input: Sentinel-1 SAR imagery (VV and VH).

Labels: Hand-labelled flood masks.

Format: GeoTIFF.

Dataset Splits

Split

Images

Training

252

Validation

89

Testing

90

Bolivia Holdout

15

Total

446

Technologies

Python

NumPy

Pandas

Rasterio

PyTorch

Matplotlib

Kaggle

Project Status

Dataset exploration completed. Preprocessing is in progress.

Evaluation Metrics

Intersection over Union (IoU)

Dice Score

Precision

Recall

Dataset Source

Sen1Floods11 Official Repository
