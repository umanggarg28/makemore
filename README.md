# makemore — Bigram Language Model

Character-level language model built from scratch, following Andrej Karpathy's [makemore series](https://github.com/karpathy/makemore).

## What it does

Learns to generate names by modeling character bigram probabilities. Trained on a dataset of names, it samples new names character by character.

## Progression in this series

| Repo | Model | Concept |
|------|-------|---------|
| **makemore** (this) | Bigram | Character frequency counts → probability table |
| [makemore_mlp](../makemore_mlp) | MLP | Learned embeddings, hidden layer, Bengio 2003 |
| [makemore_batchnorm](../makemore_batchnorm) | MLP + BatchNorm | Normalizing activations, understanding internal covariate shift |

## Stack

- Python, PyTorch, Jupyter
