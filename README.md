@'
# EX-7: HOUGH TRANSFORM

## Student Details

**Name:** SARFARAZ I

**Register Number:** 212225230252

## Aim

To perform Hough Transform on an image using OpenCV and Python for detecting lines in the image.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

1. Import all the necessary modules for the program.
2. Load an image using the `cv2.imread()` function.
3. Convert the image into grayscale using `cv2.cvtColor()`.
4. Apply Canny Edge Detection to identify edges in the image.
5. Apply the Probabilistic Hough Line Transform to detect lines.
6. Draw the detected lines on the original image.
7. Display the original, grayscale, Canny edge, and Hough Transform images using Matplotlib.

## Python Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Load the image
image = cv2.imread('me.jpeg')

# Check whether the image is loaded successfully
if image is None:
    print("Error: Image not found. Check the image path.")
    exit()

# Step 2: Convert the image into grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Step 3: Display the original image
plt.figure(figsize=(12, 8))

plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Step 4: Canny Edge Detection
canny_edges = cv2.Canny(gray_image, 50, 150)

plt.subplot(2, 2, 2)
plt.imshow(canny_edges, cmap='gray')
plt.title("Canny Edge Detection")
plt.axis('off')

# Step 5: Hough Line Transform
lines = cv2.HoughLinesP(
    canny_edges,
    1,
    np.pi / 180,
    threshold=50,
    minLineLength=50,
    maxLineGap=10
)

# Step 6: Draw detected lines
hough_image = image.copy()

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line[0]
        cv2.line(
            hough_image,
            (x1, y1),
            (x2, y2),
            (0, 255, 0),
            2
        )

plt.subplot(2, 2, 3)
plt.imshow(cv2.cvtColor(hough_image, cv2.COLOR_BGR2RGB))
plt.title("Result of Hough Transform")
plt.axis('off')

# Step 7: Display grayscale image
plt.subplot(2, 2, 4)
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

plt.tight_layout()
plt.show()
```

## Output

### 1. Input Image
<img width="764" height="513" alt="Screenshot 2026-11-29 221533" src="https://github.com/user-attachments/assets/80ca2bcd-fcee-4f27-aff5-646febdaa262" />

### 2. Grayscale Image
<img width="716" height="509" alt="Screenshot 2026-11-29 221538" src="https://github.com/user-attachments/assets/2721e0c7-5c0b-4c42-aa6a-76f69af37bcb" />

### 3. Canny Edge Detection
<img width="634" height="500" alt="Screenshot 2026-11-29 221545" src="https://github.com/user-attachments/assets/628ccfdf-7865-4852-be72-30ae204f8350" />

### 4. Hough Transform
<img width="635" height="514" alt="Screenshot 2026-11-29 221552" src="https://github.com/user-attachments/assets/445d4f8c-09b2-491a-8726-984fc63a5668" />

## Result

Thus, the Hough Transform experiment was successfully performed using OpenCV and Python to detect lines in an image.
