# DeepShield: AI Pipeline for Harmful Media Analysis

## Overview

DeepShield is an artificial intelligence project developed as part of a university Challenge-Based Learning (CBL) project at Esprit School of Engineering. The project applies deep learning and computer vision techniques to media analysis, with a focus on building and comparing models for harmful media classification.

The pipeline includes dataset preparation, media preprocessing, model training, and evaluation using standard machine learning metrics.

## Project Context

This project follows the Challenge-Based Learning methodology used during the academic CBL project:

- Engage phase: defining the challenge and understanding the problem of harmful media analysis.
- Investigate phase: exploring datasets, preprocessing strategies, and deep learning architectures.
- Act phase: implementing experiments, training models, comparing results, and documenting outcomes.

The work was completed in the academic context of Esprit School of Engineering.

## Features

- Media preprocessing
- Dataset preparation
- Deep learning model training
- Binary classification
- Model comparison
- Confusion matrix evaluation
- Experiments with Simple CNN, VGG, ResNet, EfficientNet, and R(2+1)D

## Notebooks

| Notebook | Description |
| --- | --- |
| `data-prep.ipynb` | Prepares the dataset and media files for model training and evaluation. |
| `simple-cnn-f2.ipynb` | Implements and trains a baseline Simple CNN model for binary classification. |
| `vgg-f.ipynb` | Experiments with a VGG-based deep learning model for media analysis. |
| `resnet-f.ipynb` | Experiments with a ResNet-based model for image feature learning and classification. |
| `efficientnet-f.ipynb` | Experiments with an EfficientNet-based model for efficient deep learning classification. |
| `r2plus1d-f.ipynb` | Experiments with an R(2+1)D model for spatiotemporal media analysis. |

## Tech Stack

- Python
- PyTorch
- TorchVision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV
- CNN
- VGG
- ResNet
- EfficientNet
- R(2+1)D
- Kaggle
- Google Colab
- GitHub

## Directory Structure

```text
DeepShield/
├── notebooks/
│   ├── data-prep.ipynb
│   ├── simple-cnn-f2.ipynb
│   ├── vgg-f.ipynb
│   ├── resnet-f.ipynb
│   ├── efficientnet-f.ipynb
│   └── r2plus1d-f.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/DeepShield.git
cd DeepShield
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Recommended notebook execution order:

1. `notebooks/data-prep.ipynb`
2. `notebooks/simple-cnn-f2.ipynb`
3. `notebooks/vgg-f.ipynb`
4. `notebooks/resnet-f.ipynb`
5. `notebooks/efficientnet-f.ipynb`
6. `notebooks/r2plus1d-f.ipynb`

## Results

| Model | Accuracy | Precision | Recall | F1-score |
| --- | --- | --- | --- | --- |
| Simple CNN | To be added | To be added | To be added | To be added |
| VGG | To be added | To be added | To be added | To be added |
| ResNet | To be added | To be added | To be added | To be added |
| EfficientNet | To be added | To be added | To be added | To be added |
| R(2+1)D | To be added | To be added | To be added | To be added |

## Keywords

artificial intelligence, deep learning, computer vision, PyTorch, machine learning, CNN, VGG, ResNet, EfficientNet, R2Plus1D, media analysis, harmful content detection, Esprit School of Engineering, CBL project

## Acknowledgments

This project was completed as part of an academic project at Esprit School of Engineering.

## License

This repository is intended for academic and educational use.
