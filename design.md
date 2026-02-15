# Hand and Face Landmark Detection System - Design Document

## 1. System Architecture

The system follows a real-time video processing pipeline:

Webcam → Frame Capture → Frame Preprocessing → MediaPipe Processing →
Landmark Drawing → FPS Calculation → Display Output

------------------------------------------------------------------------

## 2. Module Design

### 2.1 Video Capture Module

-   Uses OpenCV (cv2.VideoCapture)
-   Captures frames from default webcam (device 0)
-   Resizes frame to 800x600

### 2.2 Preprocessing Module

-   Converts frame from BGR to RGB
-   Sets frame as non-writeable for performance optimization

### 2.3 Landmark Detection Module

-   Uses MediaPipe Holistic model
-   Detects:
    -   Face Mesh landmarks
    -   Right hand landmarks
    -   Left hand landmarks

### 2.4 Visualization Module

-   Draws facial mesh contours
-   Draws hand connections
-   Displays FPS on top-left corner

### 2.5 Performance Module

-   Calculates FPS using time difference between frames
-   Displays integer FPS value

------------------------------------------------------------------------

## 3. Data Flow

1.  Capture frame from webcam
2.  Resize frame
3.  Convert BGR → RGB
4.  Process with MediaPipe
5.  Convert RGB → BGR
6.  Draw landmarks
7.  Calculate FPS
8.  Display output window

------------------------------------------------------------------------

## 4. Design Considerations

-   Real-time processing priority
-   Minimal latency
-   Clear visual feedback
-   Proper resource management (release camera & destroy windows)

------------------------------------------------------------------------

## 5. Future Design Improvements

-   Modularize into classes
-   Add gesture recognition engine
-   Add configuration file
-   Add logging system
-   Add GUI framework (Tkinter / PyQt)
