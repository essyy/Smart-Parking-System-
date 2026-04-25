Smart Parking AI
Parking Occupancy Detection Using YOLOv8n and Roboflow

Smart Parking AI is a computer vision project designed to detect parking space availability from parking lot images. The system uses an annotated parking dataset from Roboflow and a pretrained YOLOv8n model that was fine-tuned to classify parking spaces as either empty or occupied.

The final system focuses on identifying empty parking spaces so that drivers and parking operators can quickly understand parking availability.

Project Overview

Urban drivers often spend extra time searching for available parking spaces. This increases traffic congestion, fuel consumption, and emissions. Many parking facilities already have CCTV cameras, but these systems usually do not provide automated parking occupancy analytics.

This project uses AI to turn parking lot images into useful occupancy information. The model detects parking spaces, classifies them, and highlights available spaces for easier decision-making.

Key Features
Detects parking spaces from uploaded images
Classifies spaces as empty or occupied
Uses a pretrained YOLOv8n model
Trained with an annotated Roboflow dataset
Displays only empty parking spaces in the final output
Counts the number of available spaces
Generates a results table
Supports CSV download of detection results
Can be deployed using Streamlit
Technologies Used
Python
YOLOv8n
Ultralytics
Roboflow
Streamlit
OpenCV
Pandas
NumPy
Pillow
Google Colab
Dataset

The dataset was obtained from Roboflow and exported in YOLOv8 format.

The dataset contained two classes:

0 = empty
1 = occupied

The annotated images were used to train the model to understand the difference between available and occupied parking spaces.

Model Training

A pretrained YOLOv8n model was used for training:

model = YOLO("yolov8n.pt")

The model was fine-tuned on the annotated Roboflow parking dataset instead of being trained from scratch. This helped improve training speed and performance because YOLOv8n already had general object detection knowledge.

After training, the best model weights were saved as:

best.pt
Model Benchmarking

The trained model was evaluated on the validation dataset to measure its performance.

Validation Dataset
Item	Number
Validation Images	361
Total Labelled Spaces	3,985
Empty Spaces	1,592
Occupied Spaces	2,393
Benchmarking Results
Class	Precision	Recall	F1-Score	mAP50	mAP50-95
All Classes	0.887	0.881	0.884	0.919	0.731
Empty	0.824	0.857	0.840	0.885	0.648
Occupied	0.950	0.906	0.928	0.953	0.815
Speed Performance
Stage	Speed
Preprocessing	2.0 ms/image
Inference	4.5 ms/image
Postprocessing	2.2 ms/image

The model achieved an overall mAP50 of 91.9%, showing strong object detection performance. It performed especially well on occupied spaces, while still producing strong results for empty-space detection.

Streamlit App

The project includes a Streamlit web app that allows users to upload a parking lot image and run the trained YOLO model.

The app performs the following steps:

User uploads a parking image.
The trained YOLOv8n model processes the image.
The model detects parking spaces.
The system filters the output to show only empty spaces.
Empty spaces are highlighted on the image.
A count of available spaces is displayed.
Results can be downloaded as a CSV file.
Project Structure
smart-parking-ai/
│
├── app.py
├── best.pt
├── requirements.txt
├── README.md
└── notebooks/
    └── training_notebook.ipynb
Installation

Clone the repository:

git clone https://github.com/YOUR-USERNAME/smart-parking-ai.git
cd smart-parking-ai

Install dependencies:

pip install -r requirements.txt
Requirements
streamlit
ultralytics
opencv-python-headless
pandas
pillow
numpy
torch
torchvision
Running the App

Run the Streamlit app:

streamlit run app.py

Then open the local URL shown in the terminal.

Example Output

The system produces:

Annotated image showing empty spaces
Total count of available parking spaces
Detection confidence scores
Bounding box coordinates
Downloadable CSV results
Business Value

This project provides value for:

Parking lot operators
Shopping malls
Schools and campuses
Hospitals
Smart city systems
Property managers

The system can help reduce manual parking monitoring, improve parking efficiency, and support real-time parking availability systems.

Future Improvements
Deploy the app fully on Streamlit Cloud
Connect the system to live CCTV video
Add a real-time dashboard
Improve performance with more training images
Add parking categories such as EV, accessible, and reserved spaces
Store historical parking data for analytics
Add location-based parking availability tracking
Project Summary

Smart Parking AI demonstrates how computer vision can be used to solve a real parking management problem. By using Roboflow annotations and a pretrained YOLOv8n model, the system can detect parking spaces and identify available spots.

The project covers the full machine learning workflow, including dataset preparation, model training, benchmarking, deployment, and user interaction through a Streamlit app
