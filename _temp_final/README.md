# Chest X-Ray Debiasing Using Conditional Generative Adversarial Networks

## Introduction
This project aims to mitigate biases in chest X-ray analysis by employing a Conditional Generative Adversarial Network (CGAN) to synthesize fair data.

## Workflow
1. Run the main script: `python main.py` (Calculates AUC for all data before augmentation)
2. Use `cgan.ipynb` to generate embeddings.
3. Use synthesized data for classification using `fairness.py`.

## Requirements
- Python 3.x
- PyTorch
- Pandas
- TensorFlow

## Acknowledgments
- [MIMIC-CXR Dataset](https://physionet.org/content/mimic-cxr/2.0.0/)
