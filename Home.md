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

img1 = [cv.imread](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga288b8b3da0892bd651fce07b3bbd3a56)('box.png',cv.IMREAD_GRAYSCALE) # queryImage
img2 = [cv.imread](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga288b8b3da0892bd651fce07b3bbd3a56)('box_in_scene.png',cv.IMREAD_GRAYSCALE) # trainImage

# Initiate ORB detector
orb = cv.ORB_create()

# find the keypoints and descriptors with ORB
kp1, des1 = orb.detectAndCompute(img1,None)
kp2, des2 = orb.detectAndCompute(img2,None)

# create BFMatcher object
bf = [cv.BFMatcher](https://docs.opencv.org/3.4/d3/da1/classcv_1_1BFMatcher.html)(cv.NORM_HAMMING, crossCheck=True)

# Match descriptors.
matches = bf.match(des1,des2)

# Sort them in the order of their distance.
matches = sorted(matches, key = lambda x:x.distance)

# Draw first 10 matches.
img3 = [cv.drawMatches](https://docs.opencv.org/3.4/d4/d5d/group__features2d__draw.html#ga7d77c42960a2916217ddf202173f9ed2)(img1,kp1,img2,kp2,matches[:10],None,flags=cv.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)

plt.imshow(img3),plt.show()
```

Output:

![Feature Detection Output](https://docs.opencv.org/3.4/matcher_result1.jpg)

### Real-Time Video Processing

OpenCV allows real-time video processing by capturing frames from a camera or video file and applying various operations. You can create applications for video streaming and processing. [OpenCV Official Documentation](https://docs.opencv.org/4.x/dd/d43/tutorial_py_video_display.html)

### Image Thresholding

OpenCV provides various thresholding methods to segment an image into regions of interest based on pixel intensity values. Thresholding can be useful for image binarization and object detection. [OpenCV Official Documentation](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html)

### Histogram Equalization

OpenCV allows you to enhance the contrast of an image using histogram equalization techniques. [OpenCV Official Documentation](https://docs.opencv.org/3.4/d4/d1b/tutorial_histogram_equalization.html)

## 4. Creation Date

OpenCV was created in 1999 by Intel Corporation and later supported by Willow Garage and Itseez. The library has undergone continuous development and updates, with the latest version available as of my knowledge cutoff date being OpenCV 4.x. [Origin of the OpenCV library](https://www.oreilly.com/library/view/mastering-opencv-4/9781789533576/2de0893d-e450-417d-b336-a4143799b43d.xhtml#:~:text=OpenCV%20started%20as%20the%20brainchild,software%20(OSS)%20in%202002.)

## 5. Why OpenCV?

I selected OpenCV because it is a powerful and versatile library for computer vision and image processing tasks, as demonstrated by its extensive range of features.

## 6. Influence on Learning

Learning OpenCV has influenced my understanding of computer vision and image processing techniques. It has allowed me to work on projects related to object detection, image enhancement, feature extraction, and more in many sets and settings including Co-Op work terms.

## 7. Overall Experience

My overall experience with OpenCV has been positive. I would recommend it to anyone interested in computer vision, image processing, or machine learning applications. It is particularly useful for prototyping and developing computer vision solutions quickly and effectively.