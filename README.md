# Burn degree classification

A small convolutional neural network that classifies photos of skin burns by degree, built with TensorFlow/Keras in 2022 as the project of an Intel AI course in high school.

**Notebook:** [`Burney.ipynb`](Burney.ipynb)

## What it does

1. Pairs each image with its label file and drops images without a label
2. Splits 1,221 labeled images into training (977) and validation (244)
3. Trains a CNN with two convolution and pooling layers (7,251 parameters) for 20 epochs
4. Evaluates it with a per-class report

| Label | Images |
|---|---|
| 0 | 532 |
| 1 | 488 |
| 2 | 201 |

## Results

Validation accuracy reached about **46%**. Always guessing the largest class would give about 44%, so the model learned very little. It is not a medical tool.

## What could be improved

- **Transfer learning.** About 1,000 images are too few to train a network from scratch. A pretrained network is the natural starting point.
- **Compare with a baseline from day one,** which would have shown the problem immediately.
- **Handle the class imbalance** with class weights and data augmentation.
- **Fix the evaluation.** The classification report at the end reads the validation set twice, and the set is shuffled between reads, so predictions and labels do not line up. That is why it shows 38% and not 46%.

For a later project that compares every model with a baseline, see [moonboard-grade-prediction](https://github.com/ofekma12/moonboard-grade-prediction).

The images are not included in this repository.
