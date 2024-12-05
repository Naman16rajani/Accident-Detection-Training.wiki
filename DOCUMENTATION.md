![](https://drive.google.com/file/d/1waYVFgqGW0Z59iOUxSPXJRW8BE-QwSOe/view?usp=drive_link)
# PROJECT 2
Names : Sarvesh Gupta, Naman Rajani and Dhrumil Patel

## Section 1 Execution Instructions:
Open Android Studio On the launch page, click Get From VCS.
<img width="767" alt="Screenshot 2024-12-03 at 1 50 51 PM" src="https://github.com/user-attachments/assets/41367c25-e134-4608-9458-17717e852b72">

Enter the URL for the repository and click on Clone at the bottom right.
<img width="596" alt="Screenshot 2024-12-03 at 1 50 58 PM" src="https://github.com/user-attachments/assets/8043d978-1ca9-4c0b-b019-7749d6d95a33">

If necessary, change the directory where it is cloned. Trust the project if Android Studio asks. Android Studio should then look like this.
<img width="896" alt="Screenshot 2024-12-03 at 1 51 07 PM" src="https://github.com/user-attachments/assets/a98e248d-615d-4dd5-81a1-dab90c497110">

The files and source code are under the app directory. Android Studio should automatically get a Run Configuration set up. 
<img width="761" alt="Screenshot 2024-12-03 at 1 53 48 PM" src="https://github.com/user-attachments/assets/8116d2ed-cd5d-44d4-b362-3d7cdb38658a">

Right click on assets and go to Open In > Explorer
<img width="731" alt="Screenshot 2024-12-03 at 1 54 34 PM" src="https://github.com/user-attachments/assets/204b9b6b-707d-4076-a270-b06c32ea1dd8">

Open the Device Manager icon (blue in the picture) and ensure a virtual or physical device is selected.
<img width="689" alt="Screenshot 2024-12-03 at 1 55 13 PM" src="https://github.com/user-attachments/assets/f1d94288-9ded-40cf-b680-dd8da9005667">

Click on the Play button to the right of app to build and launch the application. The app will compile, install, and automatically open on the device.



<img width="895" alt="Screenshot 2024-12-03 at 1 58 05 PM" src="https://github.com/user-attachments/assets/ff7bb4b7-30ea-47c7-980f-14e27c9a37da">
 
## Section 2 Code Description

This project uses Vision Transformers (ViT) to detect car crashes from video or image data. The goal is to classify frames or video segments as "crash" or "no crash," enabling automated accident detection in real-time surveillance systems.

### Files and Structure:
- **`main.py`**: The main script that runs the entire pipeline, from data preprocessing to model training and inference.
- **`dataset/`**: Contains the dataset of car crash videos or images. This directory includes folders for training, validation, and testing data, organized by class.
- **`model.py`**: Defines the Vision Transformer (ViT) model architecture.
- **`train.py`**: Handles the training process, including data augmentation, optimizer setup, and model evaluation.
- **`utils.py`**: Contains helper functions for preprocessing, data loading, and evaluation metrics.
- **`requirements.txt`**: Lists the necessary Python libraries and dependencies.
- **`README.md`**: An overview of the project, setup instructions, and usage.

### How it works:
1. **Preprocessing**: Frames from videos or images are preprocessed for model input.
2. **Model Training**: ViT is trained using labeled data to classify crash events.
3. **Prediction**: Given a new frame or video segment, the trained model predicts whether a crash occurs.

This project demonstrates the power of ViT in real-world surveillance and accident detection.

# Screenshots of the app
## 1.
<img width="500" alt="IMG_3356" src="https://github.com/user-attachments/assets/5b620970-5373-4627-b9c1-ed7187a37505">

## 2.
<img width="500" alt="IMG_3357" src="https://github.com/user-attachments/assets/33468d12-8b60-4bba-b40c-0075a4837ac2">

## 3.
<img width="500" alt="IMG_3358" src="https://github.com/user-attachments/assets/1d103747-ed38-4fb8-8af0-62813724d41c">

## 4.
<img width="500" alt="IMG_3360" src="https://github.com/user-attachments/assets/c05d0f7d-fa9c-4b8a-ba66-53828a18607d">






# Youtube
https://youtu.be/88LTeu_bwfk









