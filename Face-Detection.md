# Overview 
The detection and obfuscation of pedestrian faces allow our project to retain important data while protecting the identities of pedestrians. This program uses a feature-based method to detect key facial features as it allows faces to be detected easily in different angles and environments.      
    
**detect_faces.py** - Detects the faces of pedestrians and outputs the confidence  
**blur_faces.py** - Detects the faces of pedestrians and outputs the confidence and obfuscated (blurred) faces

# Integration within the project
The object detection algorithm outputs images (frame-by-frame) of detected pedestrians with a text file containing the frame number and pedestrian coordinates. The face detection algorithm then uses those coordinates to pinpoint areas of the image to detect and obscure the pedestrian's face. By default, in case image quality or environmental conditions do not allow for clear detection, the full body of the pedestrian will be obscured. This allows for pedestrian's identities to stay private, no matter the situation. The facial detection program outputs the image with the fully detected and obscured faces of pedestrians to then be stored in the database.

# Installation of Requirements  
Please ensure all needed requirements are installed by running the following command with the given requirements.txt:   
```pip install -r requirements.txt```

# Program execution options:
## For testing functionality:   
**1) Run ```test.sh```** - this is a demo script that will take in pre-selected images and output them, running both detect_faces.py and blur_faces.py  
   
**2) Run the following command:**  
```python <py_file_name> --image <image_name> --prototxt deploy.prototxt --model res10_300x300_ssd_iter_140000.caffemodel```   
   
**<py_file_name>** : either detect_faces.py or blur_faces.py 
  
```--image```: Path to input image / image file name  

```--prototxt```: Path to Caffe 'deploy' prototxt file  

```--model```: Path to Caffe pre-trained model  

```--confidence```: Minimum probability to filter weak detections 

### Example run:  
```python detect_faces.py --image michael_scott.jpg --prototxt deploy.prototxt --model res10_300x300_ssd_iter_140000.caffemodel```


### Example output: 
After running the previous command, example output would be:   
**original image** &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; **detect_faces.py:** &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; **blur_faces.py**     
<img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/michael_scott.jpg" width="30%">
<img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/output/michael_detect.JPG" width="30%">
<img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/output/michael_blur.JPG" width="30%">