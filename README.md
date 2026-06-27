## Automatic Number Plate Recognition (ANPR) System
## Overview

This project implements an Automatic Number Plate Recognition (ANPR) system using image processing and deep learning techniques. The system automatically detects vehicle license plates from images, identifies the plate color, segments individual characters and recognizes the license plate number using a trained CNN model.

The project demonstrates a complete ANPR pipeline, from image acquisition to license plate text recognition, making it suitable for intelligent transportation systems, parking management, toll collection, and traffic monitoring applications.

## Features
Automatic license plate detection
License plate color classification
Character segmentation
CNN-based character recognition
End-to-end ANPR pipeline
Support for single-image input
Pre-trained model included (.keras)
Easy integration with web applications (Flask/Django)
System Workflow
Upload an input vehicle image.
Detect and localize the license plate.
Identify the license plate color.
Segment individual characters.
Recognize characters using the trained CNN model.
Display the detected plate number and color.


##  Demo Screenshots

###  Input Image
<img width="506" height="748" alt="Screenshot 2025-03-05 120252" src="https://github.com/user-attachments/assets/ab25d5a2-d8a7-49dd-9ac7-e90e589e019e" />

*This is an input image uploaded from files.*

---

###  Result Output
<img width="481" height="362" alt="Screenshot 2025-03-05 120419" src="https://github.com/user-attachments/assets/b807a2c2-281e-4f67-890d-342ec043f749" />

*This is the result of the above input image.*



