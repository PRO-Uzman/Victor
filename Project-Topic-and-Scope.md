# Project Topic and Scope

## Topic

**Image classification of recyclable waste on campus**

## Problem statement

Recyclable items such as plastic bottles, aluminium cans, and paper are often mixed with general waste. This project will investigate whether a machine learning model can classify an item from a photo into one of these three categories.

## Project scope

**Users:** Babcock University students and campus waste-management staff who want help identifying recyclable items.

**What the system will do:** Accept a photo of one item and predict whether it is a plastic bottle, an aluminium can, or paper. It will display the predicted category and a confidence score.

**In scope:** Classifying clear, single-item photos of plastic bottles, aluminium cans, and paper. The project will prepare labelled images, train and evaluate a classification model, and test it on images not used during training.

**Out of scope:** Classifying food waste, glass, or mixed piles of rubbish; identifying brands; locating bins; and physically sorting or disposing of waste. The model’s prediction will be guidance, not a guarantee that an item is recyclable under campus rules.

**Data source:** A labelled image dataset covering the three categories. The project team will record where the images came from and check that they may be used for coursework. If campus photos are collected, they should focus on waste items and avoid including people or identifying details.

**Expected output:** A predicted class—plastic bottle, aluminium can, or paper—and a confidence score. If a photo is unclear or does not fit the three categories, the system should indicate that it cannot classify it reliably.

## Initial requirements and evaluation

- The model should predict one of the three supported categories for an input image.
- Evaluate performance on a held-out test set that was not used to train the model.
- Report accuracy and per-class precision, recall, and F1-score so that errors in each category are visible.
- Establish a baseline model and compare the final model against it.
- Review misclassified images to identify common problems, such as poor lighting, unusual angles, or objects that do not fit a category.

## Assumptions and limitations

The project assumes each photo contains one main item and that the dataset represents the images the model will encounter. Performance may be worse on images with clutter, unusual lighting, or items that differ from the training examples. A high test score would show performance on the selected dataset; it would not prove that the model can identify every recyclable item on campus.
