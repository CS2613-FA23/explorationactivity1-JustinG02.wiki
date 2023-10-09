# OpenCV Library for Python

![OpenCV Logo](https://opencv.org/wp-content/uploads/2020/07/cropped-OpenCV_logo_white_600x.png)

## 1. Package/Library Selection

I selected the OpenCV library for Python for this exploration activity.

## 2. What is OpenCV?

OpenCV, short for Open Source Computer Vision Library, is an open-source computer vision and machine learning software library. It is designed to provide a wide range of tools and algorithms for image and video analysis, processing, and manipulation.

### Purpose

OpenCV serves the purpose of enabling developers to work with images and videos in various ways, including but not limited to: 

- **Image Processing**: You can perform operations like resizing, cropping, rotating, filtering, and thresholding on images.
- **Computer Vision**: OpenCV provides tools for object detection, face recognition, feature extraction, and more.
- **Machine Learning**: It offers machine learning algorithms for tasks such as image classification and object tracking.
- **Video Analysis**: You can process and analyze videos, extract frames, and perform real-time video processing.
- **Camera Calibration**: OpenCV helps in camera calibration and 3D reconstruction.

[OpenCV Official Documentation](https://docs.opencv.org/5.x/)

### How to Use OpenCV

To use OpenCV in Python, you first need to install it using pip:

```bash
pip install opencv-python
```

## 3. Functionalities of OpenCV

OpenCV provides a wide range of functionalities, and here are some additional features:

### Feature Detection and Matching

OpenCV offers algorithms for detecting and matching features between images, making it useful for tasks like image stitching and object recognition. Here's a basic example of feature detection and matching: [OpenCV Official Documentation](https://docs.opencv.org/3.4/dc/dc3/tutorial_py_matcher.html)
```import numpy as np
import cv2 as cv
import matplotlib.pyplot as plt

img1 = cv.imread('box.png',cv.IMREAD_GRAYSCALE) # queryImage
img2 = cv.imread('box_in_scene.png',cv.IMREAD_GRAYSCALE) # trainImage

# Initiate ORB detector
orb = cv.ORB_create()

# find the keypoints and descriptors with ORB
kp1, des1 = orb.detectAndCompute(img1,None)
kp2, des2 = orb.detectAndCompute(img2,None)

# create BFMatcher object
bf = cv.BFMatcher(cv.NORM_HAMMING, crossCheck=True)

# Match descriptors.
matches = bf.match(des1,des2)

# Sort them in the order of their distance.
matches = sorted(matches, key = lambda x:x.distance)

# Draw first 10 matches.
img3 = cv.drawMatches(img1,kp1,img2,kp2,matches[:10],None,flags=cv.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)

plt.imshow(img3),plt.show()
```

Sample Output:

![Feature Detection Output](https://docs.opencv.org/3.4/matcher_result1.jpg)

### Real-Time Video Processing

OpenCV allows real-time video processing by capturing frames from a camera or video file and applying various operations. You can create applications for video streaming and processing. Here's a basic example of converting a live video feed to grayscale: [OpenCV Official Documentation](https://docs.opencv.org/4.x/dd/d43/tutorial_py_video_display.html)

```import numpy as np
import cv2 as cv

cap = cv.VideoCapture(0)
if not cap.isOpened():
 print("Cannot open camera")
 exit()
while True:
 # Capture frame-by-frame
 ret, frame = cap.read()

 # if frame is read correctly ret is True
 if not ret:
  print("Can't receive frame (stream end?). Exiting ...")
 break

 # Our operations on the frame come here
 gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)

 # Display the resulting frame
 [cv.imshow](https://docs.opencv.org/4.x/df/d24/group__highgui__opengl.html#gaae7e90aa3415c68dba22a5ff2cefc25d)('frame', gray)
 if [cv.waitKey](https://docs.opencv.org/4.x/d7/dfc/group__highgui.html#ga5628525ad33f52eab17feebcfba38bd7)(1) == ord('q'):
 break

# When everything done, release the capture
cap.release()
```

### Image Thresholding

OpenCV provides various thresholding methods to segment an image into regions of interest based on pixel intensity values. Thresholding can be useful for image binarization and object detection. [OpenCV Official Documentation](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html)

```import cv2 as cv
import numpy as np
from matplotlib import pyplot as plt

img = cv.imread('gradient.png', cv.IMREAD_GRAYSCALE)
assert img is not None, "file could not be read, check with os.path.exists()"
ret,thresh1 = cv.threshold(img,127,255,cv.THRESH_BINARY)
ret,thresh2 = cv.threshold(img,127,255,cv.THRESH_BINARY_INV)
ret,thresh3 = cv.threshold(img,127,255,cv.THRESH_TRUNC)
ret,thresh4 = cv.threshold(img,127,255,cv.THRESH_TOZERO)
ret,thresh5 = cv.threshold(img,127,255,cv.THRESH_TOZERO_INV)

titles = ['Original Image','BINARY','BINARY_INV','TRUNC','TOZERO','TOZERO_INV']
images = [img, thresh1, thresh2, thresh3, thresh4, thresh5]
for i in range(6):
 plt.subplot(2,3,i+1),plt.imshow(images[i],'gray',vmin=0,vmax=255)
 plt.title(titles[i])
 plt.xticks([]),plt.yticks([])

plt.show()
```

Sample Output:

![Thresholding Output](https://docs.opencv.org/4.x/threshold.jpg)

### Histogram Equalization

OpenCV allows you to enhance the contrast of an image using histogram equalization techniques. [OpenCV Official Documentation](https://docs.opencv.org/3.4/d4/d1b/tutorial_histogram_equalization.html)

```from __future__ import print_function
import cv2 as cv
import argparse

parser = argparse.ArgumentParser(description='Code for Histogram Equalization tutorial.')
parser.add_argument('--input', help='Path to input image.', default='lena.jpg')
args = parser.parse_args()

src = cv.imread(cv.samples.findFile(args.input))
if src is None:
 print('Could not open or find the image:', args.input)
 exit(0)

src = cv.cvtColor(src, cv.COLOR_BGR2GRAY)

dst = cv.equalizeHist(src)

cv.imshow('Source image', src)
cv.imshow('Equalized Image', dst)

cv.waitKey()
```

Sample Input:

![Equalizer Input](https://docs.opencv.org/3.4/Histogram_Equalization_Original_Image.jpg)

Sample Output:

![Equalizer Output](https://docs.opencv.org/3.4/Histogram_Equalization_Equalized_Image.jpg)

## 4. Creation Date

OpenCV was created in 1999 by Intel Corporation and later supported by Willow Garage and Itseez. The library has undergone continuous development and updates, with the latest version available as of my knowledge cutoff date being OpenCV 4.x. [Origin of the OpenCV library](https://www.oreilly.com/library/view/mastering-opencv-4/9781789533576/2de0893d-e450-417d-b336-a4143799b43d.xhtml#:~:text=OpenCV%20started%20as%20the%20brainchild,software%20(OSS)%20in%202002.)

## 5. Why OpenCV?

I selected OpenCV because it is a powerful and versatile library for computer vision and image processing tasks, as demonstrated by its extensive range of features.

## 6. Influence on Learning

Learning OpenCV has influenced my understanding of computer vision and image processing techniques. It has allowed me to work on projects related to object detection, image enhancement, feature extraction, and more in many sets and settings including Co-Op work terms.

## 7. Overall Experience

My overall experience with OpenCV has been positive. I would recommend it to anyone interested in computer vision, image processing, or machine learning applications. It is particularly useful for prototyping and developing computer vision solutions quickly and effectively.