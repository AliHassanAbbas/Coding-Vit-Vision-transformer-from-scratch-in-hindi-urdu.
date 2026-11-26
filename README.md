# Vision Transformer (ViT) from Scratch with PyTorch

An educational, notebook-led implementation and walkthrough of the **Vision Transformer (ViT)** in PyTorch. The project explores how an image can be represented as a sequence of patch tokens and processed with Transformer-style self-attention for visual representation learning and image classification.

The explanations and lessons are in **Hindi/Urdu**, with code and technical terminology.

## Project notebook

[**Open the ViT implementation notebook**](https://github.com/AliHassanAbbas/Coding-Vit-Vision-transformer-from-scratch-in-hindi-urdu./blob/main/Coding_Vit%28Vision_transformer%29_from_scratch_in_hindi_urdu%20%281%29.ipynb)

Open the notebook in GitHub, Jupyter, or Google Colab and run the cells in order. Check the notebook itself for the exact dataset, dependencies, image dimensions, patch size, model configuration, and training settings.

## Concepts explored

- **Image-to-token representation:** dividing an image into fixed-size patches and treating the patches as a token sequence.
- **Patch embeddings:** flattening/projecting image patches into vector representations suitable for a Transformer.
- **Positional embeddings:** adding information about patch positions to the token representations.
- **Transformer encoder:** processing visual tokens with multi-head self-attention and feed-forward transformations.
- **Visual representation learning:** using attention to model relationships between image patches.
- **Classification workflow:** connecting the Transformer representation to a classification head and training workflow.

## Technical skills demonstrated

- PyTorch model construction and tensor operations
- Image patch extraction and patch-to-token representation
- Embedding layers and positional information
- Multi-head self-attention and Transformer encoder concepts
- Computer vision and image classification workflow
- Deep-learning model training and experimentation

## Why this project matters

A conventional CNN builds visual features through convolutional operations. ViT offers a different perspective: it represents an image as a sequence of patches and applies Transformer mechanisms to model relationships between them. Implementing the pipeline helps connect the original Transformer idea to computer vision.

## Video lesson

[Watch the Vision Transformer lesson on YouTube](https://www.youtube.com/watch?v=g9Y4Ghc8MII)

## Scope and reproducibility

This repository is an educational implementation. It should not be interpreted as a reproduction of a specific pretrained ViT checkpoint, a claim of state-of-the-art performance, or a benchmark result. Exact architecture settings, dataset details, and reported results should be taken from the notebook and its executed outputs. No pretrained checkpoint or performance metric is claimed here.

## Author

**Ali Hassan Abbas** — AI Researcher · PyTorch Specialist · Deep Learning Educator

- [GitHub profile](https://github.com/AliHassanAbbas)
- [Portfolio](https://alihassanabbas.github.io)
- [LinkedIn](https://www.linkedin.com/in/alihassanofficial/)
- [YouTube](https://www.youtube.com/@mrelanofficial)
