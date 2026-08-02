# Hands-On Chest X-ray Classification

A practical, notebook-based introduction to building and evaluating a convolutional neural network (CNN) for binary chest X-ray classification with PyTorch.

> This repository is intended for education and research. It is not a clinical diagnostic tool.

## Overview

The tutorial uses pediatric chest X-rays to distinguish pneumonia from normal studies. It walks through the core decisions involved in an image-classification experiment:

- loading and inspecting images and labels;
- preprocessing, resizing, and normalizing images;
- handling class imbalance;
- training a CNN-based classifier; and
- evaluating predictions with AUROC and AUPRC.

## Get started

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/baeseongsu/hands-on-chest-x-ray-classification/blob/main/20220813_kosaim_hands_on_cnn_chest_xray_classification.ipynb)

- [View the notebook on GitHub](./20220813_kosaim_hands_on_cnn_chest_xray_classification.ipynb)

## Editing from Colab

Colab opens the notebook from `main`. To contribute an edited version:

1. Open the notebook with the Colab badge above and authorize GitHub if prompted.
2. In Colab, choose **File → Save a copy in GitHub**.
3. Select `baeseongsu/hands-on-chest-x-ray-classification`, choose the `colab` branch, and keep the notebook path as `20220813_kosaim_hands_on_cnn_chest_xray_classification.ipynb`.
4. Enter a descriptive commit message, save the copy, and open a pull request from `colab` to `main` on GitHub.

Saving from Colab creates a Git commit; it is not continuous or automatic synchronization.

## Dataset

The tutorial uses the **Pediatric Chest X-Ray Images (Pneumonia)** dataset:

- [Dataset on Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- [Original study in Cell](https://www.cell.com/cell/fulltext/S0092-8674(18)30154-5)

The dataset is not distributed in this repository. Download it from the source above and follow the notebook instructions.

## Evaluation

The notebook covers common classification metrics, including:

- area under the receiver operating characteristic curve (AUROC);
- area under the precision-recall curve (AUPRC);
- accuracy, precision, recall, and F1 score; and
- confusion-matrix analysis.

## KoSAIM 2022 Summer School edition

This tutorial was originally prepared for **KoSAIM 2022 Summer School: Hands-On CNN — Chest X-ray Classification**.

- [Browse the original KoSAIM 2022 repository snapshot](https://github.com/baeseongsu/hands-on-chest-x-ray-classification/tree/kosaim-2022-summer-school)
- [View the original slides](https://docs.google.com/presentation/d/1j2YHD0k7uJAgznQqJAxSvTqPmnoAZNGjMs5hF2gTKlg/edit?usp=sharing)
- [Access the original course dataset package](https://drive.google.com/file/d/153i3zC_zD7YULZitd_dcDYSvfb7lz_Fa/view?usp=sharing)

## Contributors

- Seongsu Bae (seongsu@kaist.ac.kr)

## License

See [LICENSE](./LICENSE).
