# Using multi-frame super-resolution to upscale bad phone photos

This repository is an *educational* implementation of MSSR technique described in [Park et al, 2003 – "Super-Resolution
Image Reconstruction:
A Technical Overview"](https://perso.telecom-paristech.fr/maitre/cours/projet_superresolution/park.pdf)

## Problem:

IPhone 16 Pro cameras are decent, but when capturing 1/64 toy cars I get bad results:

![alt text](docs/hero.png)

> Note: To take these photos I used "No Fusion" app – that allowed me to turn off Apple computational photography pipeline and capture "Raw" sensor data

I want to explore how these images could be made better

# Multi shot super resolution

Idea could be explained easily – let's take multiple low resolution (LR) images of one object that would differ slightly. Then, let's combine information from all of them to create a single high resolution (HR) image.

Ref: (Park et al, 2003) https://perso.telecom-paristech.fr/maitre/cours/projet_superresolution/park.pdf

## How this works:

Survey argues:

1. Let unknown HR image be $x$
2. Let a set of known LR images be $y_k$ ($y_1, y_2, \dots, y_n$)
3. Then $y_k$ can be described as combination of linear operators:

    $$y_k = D\, B_k\, M_k\, x + n_k$$

    - $D$ is a subsampling matrix – it is the same for all LR photos
    - $M_k$ is a motion compensation matrix (a slight camera shift)
    - $B_k$ is a blur matrix
    - $n_k$ is noise (article assumes that each LR image is corrupted by noise)

4. it is then *possible* to *approximate* $x$

## Contents

### 1D – [1D.ipynb](1D.ipynb)

For better understanding I built a simple 1D example in `1D.ipynb`. In this notebook we would take a vector [0,0,1,1,0,0] and explore how it could be approximated from different shifted low resolution versions of it with different Noise and Blur levels.

We explore:
- How we can exactly restore HR signal from multiple LR ones in noiseless environment
- Why adding noise makes it impossible to recover original HR image
- How to naively approximate $M$ 

### 2D – [2D.ipynb](2D.ipynb)

This is 2D version of the same concept. In this notebook we create and measure a working pipeline for upscaling 2D images

We start with synthetic example – an 50px by 50px image of GitHub octopus:

![octopuss](/inputs/github-octopuss/github-octopuss.png)

We explore:
- Why naive 1D approach does not work in 2D
- How regularization is used in paper to help in image restoration
- How reconstruction quality changes with the number of LR images
- How MSSR compares with bicubic and Lanczos interpolation in this synthetic setup

## Results

### Synthetic image test:

![alt text](docs/synthetic-test.png)

Latest notebook comparison:

| Method | LR images | MSE | MAE | PSNR |
|---|---:|---:|---:|---:|
| Bicubic | 1 | 3.056e-02 | 1.225e-01 | 15.15 dB |
| Lanczos | 1 | 2.963e-02 | 1.214e-01 | 15.28 dB |
| MSSR smoothness | 4 | 2.073e-02 | 9.737e-02 | 16.83 dB |
| MSSR smoothness | 25 | 1.667e-02 | 8.788e-02 | 17.78 dB |

### Real world image results:

![alt text](docs/results.png)

# AI Usage

As this is educational project, I wrote all code it by hand. AI was used to help with some infra code and docs.

Outside of project code I used AI for helping me find related papers and helping me understand some concepts.

# Acknowledgements

- Park et al 2003
- https://github.com/piskelapp/piskel