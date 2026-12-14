# TruthLens — Video Deepfake Detection

TruthLens is a video deepfake detection project that analyzes facial features across video frames to classify a video as **real** or **fake**. It aims to highlight suspicious facial regions and make its predictions easier to inspect.

## Project Goals

- Extract video frames and detect faces.
- Analyze spatial and frequency features for signs of manipulation.
- Track features across frames to make a video-level prediction.
- Highlight suspicious facial regions with visual heatmaps.
- Provide a confidence score for each classification.

## Planned Analysis

The system processes video frames, extracts face crops, and analyzes them using spatial and frequency features. It combines these features and uses a temporal model to classify the video.

## Technology Stack

- **Language:** Python
- **Video preprocessing:** OpenCV for frame extraction, face detection, and face cropping
- **Spatial features:** XceptionNet or another CNN-based model
- **Frequency features:** FFT and DCT
- **Feature fusion:** Combined spatial and frequency representations
- **Temporal modeling:** LSTM or GRU for video-level classification
- **Explainability:** Grad-CAM heatmaps
- **Output:** Real/fake classification with confidence scores

## Project Structure

The repository structure may evolve as development progresses. Update this section to match the folders and files in the repository.

## Project Status

This project is under development. Some features described above may not yet be implemented.
