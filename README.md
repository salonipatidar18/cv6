## About This Repository

This repository contains the practical implementations completed as part of the Computer Vision course. The practicals focus on understanding fundamental image processing techniques using Python and OpenCV.

Each practical includes theoretical concepts, Python implementation, visual results, experimental observations and analytical questions.

## Practicals Overview

### Practical 1: Grayscale Image Conversion

**Objective:** To understand how a colour image can be converted into a grayscale image using Python and OpenCV.

**Key Concepts:**
- RGB and grayscale colour models.
- Grayscale image conversion.
- Manual grayscale conversion using the weighted formula.
- Pixel intensity values.

**Grayscale Formula:**

       ``` "Gray = 0.299R + 0.587G + 0.114B" ```

### Practical 2: RGB Channel Extraction and Visualization

**Objective:** To extract and visualize individual Red, Green and Blue channels from colour images and understand their intensity distribution.

**Key Concepts:**
- RGB colour model.
- Red, Green and Blue channel extraction.
- Channel intensity analysis.
- RGB image reconstruction.
- Green colour segmentation using RGB and HSV colour spaces.
- Comparison of segmentation techniques.

### Practical 3: Image Negative and Binary Thresholding

**Objective:** To implement image negative transformation and different thresholding techniques for improving document readability and image analysis.

**Key Concepts:**
- Grayscale image processing.
- Image negative transformation.
- Fixed binary thresholding.
- Otsu thresholding.
- Adaptive thresholding.
- Black and white pixel percentage analysis.
- Comparison of thresholding techniques.

**Image Negative Formula:**

     ```  "Negative = 255 - Grayscale"  ```

### Practical 4: Geometric Image Transformations

**Objective:** To implement geometric transformations and analyse their effects on image orientation, position, dimensions and visual quality.

**Key Concepts:**
- Image rotation (30°, 45°, 90° and 180°).
- Horizontal and vertical translation.
- Image scaling (0.5, 1.5 and 2.0).
- Horizontal and vertical flipping.
- Interpolation methods:
  - Nearest Neighbour
  - Bilinear
  - Bicubic
- Image dimension comparison.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| OpenCV | Image processing |
| NumPy | Numerical operations |
| Matplotlib | Image visualization |
| Pandas | Data analysis and tables |
| Google Colab | Development environment |

## Repository Structure
```
Computer-Vision-Practicals/
│
├── Practical1/
│   ├── Practical1_SaloniPatidar.ipynb
│   └── 01_chelsea.png
|   └── 02_coffee.png
│   └── 03_camera.png
│
├── Practical2/
│   ├── Practical2_SaloniPatidar.ipynb
│   └── 01_astronaut.png
│   └── 02_colorwheel.png
│   └── 03_hubble_deep_field.png
│   └── Artificial_Green_Object_image.png
│   └── natural_vegetation_object_image.png
│
├── Practical3/
│   ├── Practical3_SaloniPatidar.ipynb
│   └── 01_page_original.png
│   └── 02_page_low_contrast_faded.png
│   └── 03_page_uneven_illumination.png
│
├── Practical4/
│   ├── Practical4_SaloniPatidar.ipynb
│   └── 01_clock.png
│   └── 02_rocket.png
│   └── 03_astronaut.png
│
└── README.md
```

