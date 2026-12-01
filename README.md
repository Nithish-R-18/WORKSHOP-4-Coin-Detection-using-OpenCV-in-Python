# WORKSHOP 4 – COIN DETECTION USING OPENCV IN PYTHON

### Name: NITHISH R  
### Register Number: 212225230202

## AIM
To detect and count coins in an image using OpenCV and Python.

## REQUIREMENTS
- Python
- Jupyter Notebook / Anaconda
- OpenCV
- NumPy
- Matplotlib
- Input image (`coins.jpg`)

## EXPLANATION
Coin detection is a computer vision technique used to identify and count coins in an image.

In this experiment, the input image is converted into a grayscale image. Gaussian Blur is applied to reduce noise, and Canny Edge Detection is used to identify the edges of the coins.

Contours are then detected from the edges. Small contours are removed, and circles are drawn around the detected coins. Finally, the total number of coins is displayed.

## PROCEDURE
1. Import the required libraries.
2. Load the input image (`coins.jpg`).
3. Convert the image into grayscale.
4. Apply Gaussian Blur to remove noise.
5. Detect edges using the Canny Edge Detector.
6. Find contours in the edge-detected image.
7. Filter small contours and detect coins.
8. Draw circles and numbers around the detected coins.
9. Display the original image and detected coins.
10. Display the total number of coins detected.

## PROGRAM

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

image_path = "coins.jpg" 

# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)

contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

output = image.copy()

coin_count = 0
for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 3)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")

plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()

fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

## OUTPUT

### Original Image

<img width="587" height="582" alt="Screenshot 2026-12-01 192850" src="https://github.com/user-attachments/assets/a4739d61-8024-4259-a679-b3e663b34eb4" />

### Coin Detection

<img width="580" height="588" alt="Screenshot 2026-12-01 192902" src="https://github.com/user-attachments/assets/3b75ffac-231e-4fe2-b59c-e701a9c4aa25" />



<img width="1371" height="290" alt="Screenshot 2026-12-01 192925" src="https://github.com/user-attachments/assets/bf42aec3-8546-4e84-b298-820fe8e2b69c" />


## RESULT
Thus, coin detection and counting were successfully performed using OpenCV in Python. The coins were identified, marked with circles, and the total number of detected coins was displayed.
