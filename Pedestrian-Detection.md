# Overview
Pedestrian detection allows our project to optimize face detection in identifying regions of a frame to identify faces within as a kind of first pass filter. The face detection takes the coordinates of these regions, along with the unadulterated frame, and performs a feature-based detection to isolate, and obfuscate faces.

**video_demo.py:** Takes a video input, detects pedestrians, and stores all regions of interest values in a CSV formatted file along with a saved frame. These are both used by the Face Detection 
