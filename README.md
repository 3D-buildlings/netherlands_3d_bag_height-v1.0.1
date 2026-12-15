# Building Height Estimation from Satellite Imagery Using Deep Learning

A supervised deep learning pipeline for estimating building heights from RGB satellite imagery, using 3D BAG as the reference source for training labels.

The project explores pixel-wise building height regression using a U-Net architecture with a ResNet-18 encoder, combining geospatial data processing, computer vision, and model optimization.

## Overview

Building height information is essential for 3D city modeling, urban analysis, and geospatial applications. However, detailed building height data is not always available for every geographic area.

This project investigates an approach to estimating relative building heights directly from RGB satellite imagery. The 3D BAG database is used to extract reference building geometries and height measurements during training.

After training, the model can generate building height predictions from new RGB imagery without requiring direct access to 3D BAG during inference.
<img width="1100" height="619" alt="image" src="https://github.com/user-attachments/assets/000d7ad2-8f52-4e73-bfbe-ebf1984e31b0" />
## Study Area

The experiments in this project were conducted within **Amsterdam, the Netherlands**.

Amsterdam was selected as the study area for developing and evaluating the building height estimation pipeline using RGB satellite imagery and 3D BAG reference data.

The geographic scope of this version is limited to the selected study area in Amsterdam. Therefore, the reported experimental results should be interpreted within this geographic context and should not be considered evidence of validated performance across the entire Netherlands or other geographic regions.

<img width="1100" height="733" alt="image" src="https://github.com/user-attachments/assets/3428bfbf-6182-4247-b0d1-d74c0494cca6" />


## Methodology

The pipeline consists of the following main stages:

1. **Satellite Imagery Acquisition:** Obtaining RGB imagery from ESRI World Imagery.
2. **Reference Data Processing:** Extracting building geometries and relative heights from 3D BAG.
3. **Training Label Generation:** Converting building geometries and height measurements into pixel-level height maps and building masks.
4. **Spatial Data Splitting:** Using spatial blocks and buffer zones to reduce spatial data leakage between training, validation, and test sets.
5. **Deep Learning Model:** Training a U-Net model with an ImageNet-pretrained ResNet-18 encoder.
6. **Model Evaluation:** Evaluating predictions using independent test data and regression metrics.
7. **Model Optimization:** Exporting the trained model to ONNX and exploring static INT8 quantization.

## Model Architecture

- **Architecture:** U-Net
- **Encoder:** ResNet-18 (ImageNet pretrained)
- **Task:** Pixel-wise building height regression
- **Input:** RGB satellite image patches
- **Output:** Continuous building height maps (meters)
- **Loss Function:** Smooth L1 Loss

The model predicts a height value for each relevant building pixel rather than producing a single height value for an entire image.

<img width="1100" height="733" alt="image" src="https://github.com/user-attachments/assets/d1de7825-0243-493b-a179-e043c86ce0fc" />


## Data Sources

| Dataset | Purpose |
|---|---|
| ESRI World Imagery | RGB satellite imagery |
| 3D BAG | Reference building geometries and height information |
| ImageNet | Pretrained encoder weights |

## Experimental Results

The reported experiment used 864 image patches:

| Dataset Split | Number of Patches |
|---|---:|
| Training | 718 |
| Validation | 75 |
| Testing | 71 |
| **Total** | **864** |

<img width="1565" height="514" alt="image" src="https://github.com/user-attachments/assets/6999affd-2e25-47b1-89c7-1281612c151a" />
<img width="1565" height="514" alt="image" src="https://github.com/user-attachments/assets/55b691a0-5362-4e67-9066-8e3ced911c50" />
<img width="1100" height="361" alt="image" src="https://github.com/user-attachments/assets/549d1e1e-53d4-47e5-8314-2397df84d8ef" />


### Test Set Performance

| Metric | Result |
|---|---:|
| MAE | 1.839 m |
| RMSE | 2.995 m |
| Pearson Correlation | 0.7197 |

The best checkpoint was selected at epoch 69, with a validation RMSE of 2.082 meters.

These results represent the reported experimental setup and should not be interpreted as guaranteed performance across other geographic regions.

## Model Optimization

The trained model was exported to ONNX and evaluated using static INT8 quantization.

| Metric | FP32 | INT8 |
|---|---:|---:|
| Model Size | 57.61 MB | 14.56 MB |
| Average CPU Inference Time | 654.81 ms | 447.66 ms |

The quantized model achieved a smaller footprint and faster inference in the recorded CPU benchmark. Quantization effects on prediction accuracy should also be considered when evaluating deployment suitability.

## Repository Structure

```text
netherlands_3d_bag_height-v1.0.1/
│
├── README.md
└── netherlands_3d_bag_height v1.0.1.ipynb
```

## Main Implementation

The complete implementation notebook is available here:

[Open the Jupyter Notebook](./netherlands_3d_bag_height%20v1.0.1.ipynb)

## Technical Stack

- Python
- PyTorch
- Deep Learning
- U-Net
- ResNet-18
- Computer Vision
- Remote Sensing
- Geospatial Data Processing
- ONNX
- INT8 Quantization

## Limitations

Several factors may affect the reliability and generalization of the predictions:

- Quality and accuracy of reference building height data.
- Spatial resolution and visual quality of satellite imagery.
- Geographic differences in building styles and urban environments.
- Generalization to regions outside the training distribution.
- Potential accuracy changes introduced by model quantization.

The model's performance in new geographic regions requires independent validation.

## Further Reading

A detailed explanation of the methodology, data preparation, model architecture, training process, evaluation, and limitations is available in the accompanying article:

**[Estimating Building Heights from Satellite Imagery Using Deep Learning and 3D BAG Data](https://medium.com/@farnia.ayati804/estimating-building-heights-from-satellite-imagery-using-deep-learning-and-3d-bag-data-ecf39c886a78)**

---

**Repository:** [Netherlands 3D BAG Height Estimation Pipeline (v1.0.1)](https://github.com/3D-buildlings/netherlands_3d_bag_height-v1.0.1)
