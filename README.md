GAN-Based Probability Density Estimation

This project demonstrates probability density estimation using a Generative Adversarial Network (GAN) implemented in PyTorch.
The model learns the distribution of a transformed NO₂ (nitrogen dioxide) dataset and compares real vs generated data distributions.

📌 Project Overview

Dataset: NO₂ concentration values from a CSV file

Transformation: A sinusoidal perturbation based on a roll/registration number

Model: 1D Generative Adversarial Network (GAN)

Goal:

Learn the probability distribution of transformed data

Compare real and generated distributions

Estimate the PDF using Kernel Density Estimation (KDE)

🧠 Methodology

Data Loading

Load NO₂ values from data.csv

Remove missing values

Data Transformation

Apply sinusoidal transformation:

z = x + a_r * sin(b_r * x)


Constants a_r and b_r are derived from the roll number

Normalization

Standardize the transformed data before training

GAN Architecture

Generator: Fully connected neural network

Discriminator: Binary classifier to distinguish real vs fake data

Training

Optimizer: Adam

Loss: Binary Cross Entropy

Epochs: 4000

Evaluation

Compare histograms of real and GAN-generated data

Estimate PDF using Gaussian KDE

🏗️ Model Architecture
Generator

Input: Random noise (1D)

Hidden layers: 2 × Dense (32 units, ReLU)

Output: Generated sample (1D)

Discriminator

Input: Data sample (1D)

Hidden layers: 2 × Dense (32 units, LeakyReLU)

Output: Probability (real/fake)

📊 Results

Histogram comparison shows GAN successfully learning the data distribution

KDE plot provides a smooth estimated probability density function

🛠️ Technologies Used

Python

PyTorch

NumPy

Pandas

Matplotlib

Scikit-learn

📁 Files
├── Assign2_102317216.ipynb   # Main notebook
├── data.csv                 # Input dataset
├── README.md                # Project documentation

🚀 How to Run

Clone the repository

git clone <repo-link>
cd <repo-folder>


Install dependencies

pip install numpy pandas matplotlib scikit-learn torch


Open the notebook

jupyter notebook Assign2_102317216.ipynb

✨ Future Improvements

Use Wasserstein GAN (WGAN) for better stability

Try higher-dimensional data

Compare GAN results with traditional KDE directly

👤 Author

Sarthak Sharma
B.Tech Computer Science Student
