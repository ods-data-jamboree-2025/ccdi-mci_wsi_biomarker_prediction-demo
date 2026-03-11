# Binary Biomarker Prediction from Whole Slide Images (WSI)
Demonstration of workflows used for binary biomarker prediction from whole slide images (WSI). Includes (1) slide-level embedding baselines using classical ML models and (2) light fine-tuning of a pretrained attention-based MIL model (FEATHER).

While the original jamboree project focused on pediatric Gliomas and specifically:
+ BRAFV600E mutation prediction
+ KIAA1549::BRAF fusion prediction


this repository intentionally keeps things task-agnostic. The goal is to demonstrate reusable modeling patterns for any binary biomarker prediction task using WSI features.

# Feature Extraciton 
Features used in this analysis were pre-extracted using a foundation model. We used [TRIDENT](https://github.com/mahmoodlab/TRIDENT) for this extraction. 

TRIDENT handles:
+ Whole slide patching
+ Patch-level inference using patch encoders
+ Feature storage
+ Coordinate tracking
+ Slide-level inference using slide encoders

For installation instructions and usage details, please refer to the TRIDENT repository

# Pretrained Mulitple Instance Learning Model (FEATHER):
+ the patch level aggregation example uses FEATHER, a pretrained Attention Based Multiple Instance Learning model.

In this repo we show:
+ Loading a FEATHER backbone
+ Adding a Classifier Head
+ Light Finetuning with CV
+ Optional weight freezing

The pretrained weights and create_model() code is not included in this repository

Please refer to the MIL-Lab repository for instructions for obtaining model weights and dependencies.

[MIL-Lab FEATHER repo](https://github.com/mahmoodlab/MIL-Lab)


# Notebook 1 (frozen_feature_evaluation.ipynb): Slide-Level Embedding Baseline

**Goal**: Demonstrate a simple baseline using precomputed slide-level embeddings (i.e. those extracted from TITAN)

## Approach:
+ input: one slide embedding per wsi
+ model: ML classifier (i.e. Logistic Regression, MLP, Random Forest, ect..)
+ validation strategy: stratified 5-fold cross-validation

# Notebook 2 (feather_finetuning.ipynb) Patch Level Finetuning of a Pretrained MIL Model : 

**Goal**: Demonstrate the light fine-tuning of a pretrained ABMIL model for more task specific finetuning of extracted foundation model features.

## Approach:
+ input: k patch-level embeddings per wsi
+ model: pretrained ABMIL backbone (FEATHER)
+ validation strategy: stratified 5-fold cross-validation

# Acknowledgements
+ Developed during the NCI Office of Data Sharing Data Jamboree
+ Inspired / Adapted from work in the following repositories
    + [TITAN](https://github.com/mahmoodlab/TITAN/blob/main/titan/finetune.py#L303) ,[TRIDENT ABMIL](https://github.com/mahmoodlab/TRIDENT/blob/main/tutorials/3-Training-a-WSI-Classification-Model-with-ABMIL-and-Heatmaps.ipynb), and [MIL-Lab](https://github.com/mahmoodlab/MIL-Lab)

# Notes
+ This repository is intended for demonstration purposes only
+ All inital findings made by our team during this project are preliminary and still being validated
