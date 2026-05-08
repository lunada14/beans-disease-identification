# Beans Disease Classification with CNN, ResNet, and VGG

Image classification of bean leaf diseases using a custom CNN compared against transfer learning with ResNet and VGG architectures.

## Overview

This project classifies images of bean leaves into three categories:
- **Healthy**
- **Angular Leaf Spot**
- **Bean Rust**

Three models are trained and compared to evaluate the trade-off between a lightweight custom CNN and deeper pre-trained architectures fine-tuned on the dataset.

## Dataset

The [Beans dataset](https://github.com/AI-Lab-Makerere/ibean) contains roughly 1,300 labeled images of bean leaves collected in Uganda, split into training, validation, and test sets. Images are resized to 224×224 pixels to match the input requirements of the pre-trained models.
