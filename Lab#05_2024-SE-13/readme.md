Digital Image Processing – Lab Task 05

Topic: Spatial Filtering and Convolution

1. Objective

The objective of this lab is to implement two-dimensional convolution from first principles and apply Mean, Gaussian, and Median filters to remove noise from images. The results are also verified against OpenCV.

2. Tools and Libraries

The following tools and Python libraries are used:

Python 3

Jupyter Notebook

NumPy

OpenCV (cv2)

Matplotlib

Scikit-image

3. Test Images

Three grayscale test images are used in this lab:

Camera

Coins

Chelsea

The original images are kept unchanged for comparison.

4. Tasks Performed

Loaded three test images using Scikit-image.

Implemented a custom conv2d_loop() function using nested loops.

Applied kernel flipping and reflect padding.

Verified custom convolution results against OpenCV.

Implemented Gaussian noise and Salt-and-Pepper noise generation.

Used a fixed random seed (seed=5) for reproducibility.

Applied Mean, Gaussian, and Median filters.

Compared filtering results using 3×3, 5×5, and 7×7 kernel sizes.

Performed dry-run calculations for Mean and Gaussian filters.

Checked output image shape, data type, and pixel range.

5. Filters Used

Filter

Purpose

Mean Filter

Smooths images by averaging neighboring pixels.

Gaussian Filter

Smooths images using Gaussian weights.

Median Filter

Removes salt-and-pepper noise using median values.

6. Noise Types

Gaussian Noise: Random noise generated using a Gaussian distribution with sigma=20.

Salt-and-Pepper Noise: Random black (0) and white (255) pixels added to images with amount=0.05.

7. Results and Observations

The filtering results were displayed and compared with the original clean images.

Mean and Gaussian filters reduce Gaussian noise.

Median filtering is effective for removing salt-and-pepper noise.

Larger kernel sizes provide more smoothing but reduce fine image details.

Reflect padding maintains the original image dimensions.

8. Dry-Run Exercises

Two numerical exercises were performed:

3×3 Mean Kernel (1/9)

3×3 Gaussian Kernel (1/16)

The calculated results were verified against the Python notebook outputs.

9. Conclusion

In this lab, I learned how to implement 2D convolution, generate different types of image noise, and apply Mean, Gaussian, and Median filters. I also learned how kernel size affects image smoothing and how to verify image-processing results using OpenCV.

10. Repository Contents

Completed Jupyter Notebook (.ipynb)

Filtering comparison results

Noise comparison results

Kernel-size comparison results

Submitted by: Sughra Mumshad
