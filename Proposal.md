# 1. Goal Statement
***
The goal of this project is to develop a mobile computer vision application that
assists visually impaired users by detecting obstacles and reading text from signs
in real time.
The system uses an Android smartphone camera to capture live video, identify
objects, and perform Optical Character Recognition (OCR) on textual content.
Detected text is presented visually on the screen and audibly through
text-to-speech feedback, allowing users to navigate their environment safely and
independently.

**1.1 Input**  
Input to the system will be live camera video frames captured through the
smartphone.
The application is optimized for well-lit environments such as sidewalks and
hallways.
Text on signs should be in high contrast against the background, and the camera
should face the text within approximately 20 degrees for accurate recognition.
The detection model will handle both static and dynamic obstacles.
![Figure 1: Example Input Scene – Street signs and pedestrian crossing area captured by the smartphone camera for real-time detection and text reading.](https://amylpeterson.com/wp-content/uploads/2022/07/IMG_4010-1-Ped-Xing-arrow-pointing-wrong-way.jpeg)
**Figure 1: Example Input Scene** – Street signs and pedestrian crossing area captured by the smartphone camera for real-time detection and text reading.

**1.2 Output**  
The system outputs a processed image with detected obstacles and sign text
highlighted using bounding boxes.
Recognized text is displayed in large, legible font on the screen and
simultaneously converted to audio using text-to-speech.

The goal is to provide dual visual and auditory feedback suitable for users with
varying degrees of visual impairment.
