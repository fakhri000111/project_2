Document Intelligence System - Project 2
This is a document processing pipeline I built for my Intro to Applied AI class.

It basically takes pictures of unstructured documents—like invoices, receipts, and contracts—pulls the text out, and turns it into clean, organized JSON data. The whole pipeline is wrapped in a FastAPI backend so it's easy to interact with.
 How it works
I built this out over 4 weeks, tackling a different piece of the puzzle each week:

Week 5 (OCR Basics): Extracting text from images using Tesseract and EasyOCR, plus some basic image cleanup with OpenCV.

Week 6 (Advanced Preprocessing & CNNs): Fixing skewed scans, removing noise, and building a custom CNN from scratch to recognize handwritten digits (using the MNIST dataset).

Week 7 (Data Extraction): Using Regex and spaCy (Named Entity Recognition) to actually find and pull out useful info like dates, totals, invoice numbers, and company names.

Week 8 (Classification & API): Training a TF-IDF and Logistic Regression model to auto-categorize the documents (e.g., figuring out if an image is a receipt or a contract on its own), and deploying the whole thing using FastAPI.

Built With
Python

OCR: Tesseract, EasyOCR

Computer Vision: OpenCV (cv2), scikit-image, imutils

Machine Learning: TensorFlow/Keras, Scikit-Learn

NLP: spaCy, Regex (re)

API Engine: FastAPI, Uvicorn

 How to run it
1. Install Tesseract
You'll need the actual Tesseract engine installed on your machine before the Python wrapper will work.

Linux: sudo apt-get install tesseract-ocr

Windows/Mac: Download and install the binaries from the official Tesseract repo.

2. Install Python Packages
Run this to grab all the dependencies:

Bash
pip install pytesseract easyocr opencv-python tensorflow keras scikit-image imutils spacy
