Air Pollution Analysis using Image Processing

A MATLAB project that estimates haze levels in photographs as a visual indicator of air pollution, using image processing techniques.
<img width="1513" height="586" alt="image" src="https://github.com/user-attachments/assets/efb7373d-11a9-4ef7-ab3f-a8f1f8d01955" />
<img width="1515" height="613" alt="image" src="https://github.com/user-attachments/assets/d825db95-e8c7-4d0f-868f-248e15413898" />


Overview

Polluted air often shows up in photos as haze, which lowers the contrast of the scene. This project processes 10 sample images, measures their contrast, and compares the estimated haze level across them.

Method

For each of the 10 images, finalcode.mlx:

Reads the image and converts it to grayscale (rgb2gray)
Normalizes pixel values to the range 0 to 1
Applies a Gaussian filter (imgaussfilt, sigma = 5) to smooth the image
Subtracts the smoothed image from the original to get a contrast image
Calculates the haze level as the mean of the contrast values
Calculates the average contrast of every row of the image
Plots the original image next to its contrast image, a 50-bin histogram of the contrast values, and the row-wise average contrast

Finally, one bar chart compares the haze level of all 10 images.

Results

For every image the program produces:

the original image and its contrast image, side by side
a histogram of the contrast values
a plot of the average contrast per row

Across all images it produces a comparison bar chart of the mean haze level.

Limitations and Future Work
The haze level here is a proxy. The mean of (image minus smoothed image) is centred near zero, so values can be negative and are best used to compare images with each other, not as an absolute pollution measure.
The results have not been checked against real air quality data (such as AQI readings).
Possible improvements: use a standard haze measure such as the dark channel prior, use RMS contrast, and compare the haze scores with measured air quality values.
Tools Used
MATLAB (developed in MATLAB Online)
Image Processing Toolbox
Project Structure
air-pollution-analysis/
├── finalcode.mlx        # main script (run this)
├── image1.jpeg ... image10.jpeg   # sample input images
└── README.md
How to Run
Clone or download this repository.
Open MATLAB (desktop or MATLAB Online) with the Image Processing Toolbox available.
Keep finalcode.mlx and the 10 images in the same folder.
Open finalcode.mlx and click Run.
What I Learned
Applying grayscale conversion, normalization and Gaussian filtering in MATLAB
Measuring image contrast and visualizing results with histograms, line plots and bar charts
Recognizing the limits of a simple metric and how to improve it
Author

Bhavana Ellur GitHub: @bhavana-ellur
