# DIPT-WORKSHOP-4-Coin-Detection-Using-OpenCV-in-Python

# NAME : Pavan Kalyan P
# REG NO : 212225240104
# Aim
To detect and count coins in an input image using OpenCV by applying image preprocessing, Canny edge detection, and contour detection.
# Requirements
- Python
- Jupyter Notebook
- OpenCV (cv2)
- NumPy
- Matplotlib
- Input image (coin.jpg)
# Steps
1. Open Jupyter Notebook.
2. Import the required libraries: OpenCV, NumPy, Matplotlib, and os.
3. Specify the input image path as coin.jpg.
4. Read the input image using OpenCV.
5. Convert the image into grayscale.
6. Apply Gaussian Blur to reduce noise.
7. Apply Canny Edge Detection to identify the edges of the coins.
8. Find the external contours in the edge-detected image.
9. Filter out small contours to remove noise.
10. Detect coin-shaped regions using the minimum enclosing circle.
11. Draw a green circle and a numerical label around each detected coin.
12. Display the original image, intermediate processing stages, and the final detected-coin image.
13. Print the total number of coins detected.
# Algorithm
Input Coin Image
       ↓
Read Image
       ↓
Convert to Grayscale
       ↓
Apply Gaussian Blur
       ↓
Canny Edge Detection
       ↓
Find Contours
       ↓
Filter Small Contours
       ↓
Detect Coins Using Minimum Enclosing Circle
       ↓
Draw Circles and Labels
       ↓
Display Result and Coin Count
# PROGRAM
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

# Input image path
image_path = "coin.jpg"

# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur and Canny Edge Detection
blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)

# Find external contours
contours, _ = cv2.findContours(
    edges.copy(),
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

# Detect and count coins
output = image.copy()
coin_count = 0

for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Find minimum enclosing circle
    ((x, y), radius) = cv2.minEnclosingCircle(contour)

    if radius > 15:
        coin_count += 1

        # Draw circle and coin number
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(
            output,
            f"{coin_count}",
            (int(x - 10), int(y + 10)),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.6,
            (0, 0, 255),
            2
        )

print(f"Total coins detected: {coin_count}")

# Display original and detected coin images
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

# Display all image-processing stages
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap="gray")
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap="gray")
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap="gray")
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```
# OUTPUT

**Original image**

<img width="402" height="441" alt="image" src="https://github.com/user-attachments/assets/1bf2f474-2223-47cc-8eb4-a84bf7f264f2" />


**Coin Detected image**

<img width="411" height="432" alt="image" src="https://github.com/user-attachments/assets/582b0a0d-82d9-4e58-b1de-e369b7069393" />

**Gray scale**

<img width="202" height="217" alt="image" src="https://github.com/user-attachments/assets/8df18b6e-a992-436c-afe9-29a02160186c" />


**Blurred image**

<img width="207" height="212" alt="image" src="https://github.com/user-attachments/assets/faa4cc6e-2ed1-424a-855f-77c6dce1c729" />


**Edge detection**

<img width="205" height="218" alt="image" src="https://github.com/user-attachments/assets/c58e405d-9673-4f9b-8618-d8ea08a5cb30" />


# RESULT
THUS, the coins in the input image were successfully detected and counted using OpenCV, Gaussian Blur, Canny Edge Detection, and contour detection.
