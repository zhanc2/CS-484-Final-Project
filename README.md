# CS-484-Final-Project
Implementation of Self-Supervised Monocular Depth-Estimation by Charles Zhang and Jay Ren, final project for CS 484 Computational Vision taken in Fall 2026.

We trained a model to take in a normal 2D image and output predicted depth (how far it is away from the camera) for every pixel.

<img width="968" height="802" alt="image" src="https://github.com/user-attachments/assets/1d478c00-d32c-4650-9cd4-43bcdabf82d8" />

The model was self-supervised, trained using stereo images; during inference, it only takes in the left image as input.
