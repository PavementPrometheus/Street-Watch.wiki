# Overview 
The detection and obfuscation of pedestrian faces allow our project to retain important data while protecting the identities of pedestrians. This program uses a feature-based method to detect key facial features as it allows faces to be detected easily in different angles and environments. 
    
**detect_faces.py:** Detects the faces of pedestrians and outputs the confidence  

**blur_faces.py:** Detects the faces of pedestrians and outputs the confidence and obfuscated faces 

### Table of Contents 
* [Project Integration](#Integration-within-the-project)    
* [Requirements Installation](#Installation-of-Requirements)    
* [Execution Options](#Program-execution-options)    
  * [Functionality Testing](#For-testing-functionality)    
  * [Specific Testing](#For-testing-specific-images)     
  * [Example Run and Output](#Example-run)   
* [Input Variation](#Input-variation)
* [Feature-based Method](#Feature-based-Facial-Detection)  

# Integration within the project
The object detection algorithm outputs images (frame-by-frame) of detected pedestrians with a text file containing the frame number and pedestrian coordinates. The face detection algorithm then uses those coordinates to pinpoint areas of the image to detect and obscure the pedestrian's face. By default, in case image quality or environmental conditions do not allow for clear detection, the full body of the pedestrian will be obscured. This allows for pedestrian's identities to stay private, no matter the situation. The facial detection program outputs the image with the fully detected and obscured faces of pedestrians to then be stored in the database.

# Installation of Requirements  
First, make sure your local machine is running python version 2.7. If not, download it here: [Python 2.7](https://www.python.org/downloads/)  
Please ensure all needed requirements are installed by running the following command with the given requirements.txt:   
```pip install -r requirements.txt```

# Program execution options:
## For testing functionality:   
**1) Run ```test.sh```** - This is a demo script that will take in pre-selected images and output them, running both detect_faces.py and blur_faces.py  

## For testing specific images:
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

# Input variation
Due to the feature-based method, the face detection program is able to detect pedestrians at varying angles and depths. A variety of images were tested to accunt for real-world situations. 
### Input images:  
<img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/hipsters.jpg" width="30%" height="270px"> <img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/texting.jpg" width="24%" height="270px"> <img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/seniors.jpg" width="42%" height="270px">
      
### Output images:  
 
<img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/output/hipsters_blur.JPG" width="30%" height="270px"> <img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/output/texting_blur.JPG" width="24%" height="270px"> <img src="https://github.com/PavementPrometheus/Street-Watch/blob/master/Facial_Detection/output/seniors_blur.JPG" width="42%" height="270px">

# Feature-based Facial Detection
<img align="left" src="https://ibug.doc.ic.ac.uk/media/uploads/images/research/static_facial_features/point_detection_research_slide.png" width="360px" height="220px">  

Feature-based method takes a bottom-up approach where the program detects facial features first and works to detect invariant features. For this method, the features are detected through examining the edge, intensity, color, shape, etc. of a facial feature. The image is examined to find common variances in the face, grouping the components together to ensure they match. Strengths of using the Feature-based method for detection are that facial features are more likely to be located despite the orientation of the face. If a person is faced to the side or ad a different direction, the program is not fazed as it is not looking at the overall face but the distinctive features.