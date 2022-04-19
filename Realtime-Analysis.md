# Embedded real-time face recognition
The main use of the defined 'Detect' class for face recognition, multiple trials of each parameter was finally determined as the scale factor of the search window, scaleFactor=1.1; the number of overlaps that constitute the matrix of adjacent to the detected face, minNeighbors=2; the minimum size of the detection window is 30 * 30pixels.

The video stream used in this face recognition method is captured by a camera connected to the embedded system at a resolution of 480x367pixels and frame rate of 30fps. the recognition process generates low latency and meets the real-time requirements.

The final recognition result is displayed in the QT window in real time.