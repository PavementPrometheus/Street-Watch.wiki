# Overview
Pedestrian detection allows our project to optimize face detection in identifying regions of a frame to identify faces within as a kind of first pass filter. The face detection takes the coordinates of these regions, along with the unadulterated frame, and performs a feature-based detection to isolate, and obfuscate faces.

**video_demo.py:** Takes a video input, detects pedestrians, and stores all regions of interest values in a CSV formatted file along with a saved frame. These are both used by the Face Detection 

# Requirements For Setup

1. Download Anaconda3
2. Download Pytorch 1.0 from Anaconda prompt
3. Download OpenCV from Anaconda prompt
4. Download NumPy from Anaconda prompt
5. Download and install CUDA specific to GPU
6. Download yolov3.weights from google drive
   - https://drive.google.com/a/oregonstate.edu/file/d/1TD6mVECAa86DxqGQdZblFu_iN5RsSsyA/view?usp=sharing
7. Place yolov3.weights into Object_Detection
   - `cd ~/Downloads`
   - `mv yolov3.weights ~/Street-Watch/Object_Detection`
8. Follow Web API instructions above
9. While Web API service is running, run video_demo
   - `cd ~/Street-Watch/Object_Detection`
   - `python video_demo.py --video SeattleSeventhAndOlive.mp4`
10. Look in output folder to play video post obfuscation
   - `cd ~/Street-Watch/Object_Detection/output`
   - `<video player name> result_SeattleSeventhAndOlive.mp4`
11. Run HTTP GET request for stored data from Web API
   - `curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://192.168.99.100:4000/pavement`