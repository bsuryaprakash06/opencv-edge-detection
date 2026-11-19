# OpenCV Edge Detection

## Objective
This project implements and evaluates classical spatial edge detection and image gradient filtering techniques using OpenCV and NumPy in Python. Applied to an architectural test image (`WhiteHouse.jpg`), the experiment demonstrates and compares how different first-order and second-order differential operators extract structural boundaries, building silhouettes, and fine textural transitions.

## Algorithm / Approach
The workflow, implemented in `Edge-Detection.ipynb`, converts the input image to grayscale and applies five standard edge detection methods:

1. **Sobel Operator**: Computes first-order spatial gradients along the horizontal and vertical axes using 3x3 convolution kernels (`cv2.Sobel`). The directional gradients are combined using Euclidean magnitude (`cv2.magnitude`) and scaled to absolute values.
2. **Prewitt Operator**: Utilizes custom 3x3 horizontal and vertical difference kernels applied via 2D convolution (`cv2.filter2D`), combining directional components with equal weighting via `cv2.addWeighted`.
3. **Roberts Cross Operator**: Applies compact 2x2 diagonal difference kernels via `cv2.filter2D` and blends the outputs to capture sharp, localized diagonal intensity transitions.
4. **Laplacian Operator**: A second-order isotropic derivative operator implemented via `cv2.Laplacian` that detects zero-crossings and sharp intensity variations across all directions without directional preference.
5. **Canny Edge Detector**: A multi-stage optimal edge detection algorithm (`cv2.Canny`) incorporating Gaussian smoothing, gradient magnitude and direction computation, non-maximum suppression, and hysteresis thresholding with lower and upper bounds of 100 and 200.

## Results
The comparative performance of each detector is visualized directly within `Edge-Detection.ipynb` using Matplotlib:
- **Sobel and Prewitt Detectors**: Successfully capture prominent architectural contours—including the portico columns, roof pediment, and window frames. The Sobel operator exhibits slightly smoother responses and lower noise due to inherent Gaussian weighting in its kernel.
- **Roberts Cross Detector**: Produces narrow, sensitive edge lines, but exhibits elevated vulnerability to high-frequency image noise due to its small 2x2 spatial kernel.
- **Laplacian Detector**: Highlights rapid intensity changes across all orientations, clearly delineating fine architectural edges while retaining significant background texture noise from surrounding foliage.
- **Canny Detector**: Yields clean, thin, single-pixel-wide binary contours with excellent suppression of noise and robust edge connectivity across the building structure.

## References
- Canny, J., "A Computational Approach to Edge Detection," *IEEE Transactions on Pattern Analysis and Machine Intelligence*, Vol. PAMI-8, No. 6, pp. 679-698, 1986.
- Gonzalez, R. C., and Woods, R. E., *Digital Image Processing*, 4th Edition, Pearson, 2018.
- OpenCV Documentation: [Image Gradients](https://docs.opencv.org/4.x/d5/d0f/tutorial_py_gradients.html) and [Canny Edge Detection](https://docs.opencv.org/4.x/da/d22/tutorial_py_canny.html).
