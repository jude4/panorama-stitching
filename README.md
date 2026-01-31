# Panorama Stitching Project

This repository contains the solution for Computer Vision Homework 6, focusing on creating panoramic images from drone video footage.

## Project Structure

- `Solution.ipynb`: The main Jupyter Notebook containing the stitching algorithm, frame extraction logic, and analysis.
- `panorama_v1.jpg`: Generated panorama from the angled view video.
- `panorama_v2.jpg`: Generated panorama from the top-down view video.

## Prerequisites

To run the notebook, you need the following Python libraries:

- `opencv-python` (cv2)
- `numpy`
- `matplotlib`
- `jupyter`

## Usage

1.  **Data Setup**: Ensure the video files (`Gura_Portitei_1_test.mp4` and `Gura_Portitei_2_test.mp4`) are located in a `videos` directory relative to the project root (e.g., `../videos`).
2.  **Run the Notebook**: Open `Solution.ipynb` and execute the cells.
    - The notebook will extract frames from the videos.
    - It will compute homographies between consecutive frames using SIFT/ORB features.
    - It maps the frames onto a common canvas to create the panorama.

## Methodology

The stitching pipeline consists of:
1.  **Frame Extraction**: Sampling frames at a fixed stride from the input video.
2.  **Feature Detection**: Using SIFT (or ORB as fallback) to find keypoints.
3.  **Matching**: Finding correspondence between frames.
4.  **Homography**: Estimating the geometric transformation using RANSAC.
5.  **Warping & Blending**: Warping images to the reference plane and overlaying them.

## Observations

-   **Top-Down View (Video 2)**: Easier to stitch due to the planar ground assumption holding true, resulting in a consistent linear strip.
-   **Angled View (Video 1)**: More challenging due to perspective distortion and parallax, causing the stitched output to curve or fan out.
