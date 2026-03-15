# Conditional GAN for Controlled Image Generation

TensorFlow | Keras | Generative AI | Deep Learning

This project implements a **Conditional Generative Adversarial Network (cGAN)** for generating images conditioned on class labels. Unlike traditional GANs that generate samples purely from random noise, a Conditional GAN incorporates label information, allowing the model to produce images corresponding to specific categories.

The implementation is built using **TensorFlow and Keras**, and demonstrates how conditional generative models can be trained and used for controlled image synthesis.

---

## Project Overview

Generative Adversarial Networks (GANs) consist of two neural networks trained simultaneously:

**Generator**

- Takes a random latent vector as input
- Generates synthetic images

**Discriminator**

- Distinguishes between real and generated images

In a **Conditional GAN**, both networks also receive **class label information**, allowing the generator to create images that belong to a specified class.

This project implements:

- Conditional generator architecture
- Conditional discriminator architecture
- Custom GAN training loop using TensorFlow
- Image generation using trained generator
- Class interpolation visualization

---

## Dataset

The model is trained using a **binary image classification dataset (Cats vs Dogs)**.

Images are:

- Loaded from a local dataset directory
- Resized to **64 × 64 resolution**
- Normalized to the **[0,1] pixel range**
- Converted to **one-hot encoded labels**

The model learns to generate images corresponding to the two classes:

- Class 0 → Cat
- Class 1 → Dog

---

## Model Architecture

### Generator

The generator transforms a **latent noise vector combined with class labels** into an image.

Architecture components:

- Dense projection layer
- Feature map reshaping
- Transposed convolution layers for upsampling
- Final convolution layer for RGB image output

---

### Discriminator

The discriminator acts as a binary classifier that determines whether an image is **real or generated**.

Architecture components:

- Convolutional feature extraction layers
- LeakyReLU activations
- Global pooling layer
- Final classification layer

The discriminator receives both:

- the image
- the class label conditioning

---

## Training Approach

Training is performed using a **custom training loop implemented with TensorFlow GradientTape**.

Each training step includes:

1. Generating fake images using the generator
2. Training the discriminator to classify real vs fake images
3. Training the generator to fool the discriminator
4. Updating generator and discriminator parameters independently

The model uses:

- **Adam optimizer**
- **Binary Cross Entropy loss**
- **Latent space dimension = 128**

---

## Results

After training, the generator can produce images conditioned on class labels.

The notebook also demonstrates **class interpolation**, where the generator gradually transitions between class conditions while generating images.

This helps visualize how the model responds to different conditioning inputs.

---

## Future Improvements

Potential improvements to the model include:

- Training on larger datasets
- Higher resolution image generation
- Using stabilized GAN variants such as **WGAN-GP**
- Exploring modern generative architectures such as **StyleGAN** or **diffusion models**

---

## Author

**Md Imtiaz Kamrul**

PhD Student  
Electrical and Computer Engineering  
The University of Alabama  


---
