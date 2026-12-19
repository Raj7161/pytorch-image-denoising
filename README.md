# pytorch-image-denoising
PyTorch image-denoising project comparing a small CNN with Gaussian smoothing on synthetic grayscale images. Includes training, validation and test splits, MSE/PSNR/SSIM evaluation and visual comparisons. A learning project for developing practical skills in scientific imaging.

Image Denoising with PyTorch
A small learning project comparing a convolutional neural network (CNN) with Gaussian smoothing. The goal is to reduce artificial image noise while preserving the underlying shapes.
Dataset
- 100 synthetic grayscale images, each 64 x 64 pixels.
- Squares with different sizes, positions and brightness levels.
- Additive Gaussian noise: mean 0 and standard deviation 0.2.
- Split: 60 training, 20 validation and 20 test image pairs.
- Random seeds: 123 for data generation and 42 for model initialisation.
Each noisy image is paired with its clean reference. Pairs stay together within one split.
Methods
- CNN: three 3 x 3 convolutional layers with channels 1 -> 8 -> 8 -> 1; ReLU after the first two layers.
- Training: Adam optimiser, learning rate 0.001, batch size 10, and 20 epochs. The checkpoint with the lowest validation MSE is selected.
- Baseline: Gaussian smoothing; sigma is selected from 0.5, 1.0 and 2.0 using validation MSE.
Evaluation
All three methods are compared on the same 20 held-out test images. Lower MSE is better; higher PSNR and SSIM are better under those metrics. PSNR and SSIM are averaged across images using data_range=1.0.
Method	MSE	Mean PSNR (dB)	Mean SSIM
Noisy input	
Gaussian smoothing	
CNN	
Replace the pending entries with verified results from your own run.
Running the project
Dependencies: Python, PyTorch, NumPy, SciPy, Matplotlib and scikit-image. Open the project notebook in Jupyter or VS Code and run its cells in order. The exercise supports CPU execution.

The save cell creates denoising_results/cnn_weights.pth, metrics.csv and comparison.png. 

PyTorch image-denoising project comparing a small CNN with Gaussian smoothing on synthetic grayscale images. Includes training, validation and test splits, MSE/PSNR/SSIM evaluation and visual comparisons. A learning project for developing practical skills in scientific imaging..
