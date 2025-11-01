# Cell-Type-Classification-in-Blood-Smear-Images-using-Classical-Image-Processing-and-Machine-Learning
This project implements an interpretable and lightweight approach to identify and classify blood cells (WBCs, RBCs, and Platelets) from microscopic images using the BCCD dataset.
Instead of relying on deep learning, this project focuses on feature-based machine learning — combining classical image processing (thresholding, contour extraction, morphological analysis) with ML models such as Random Forest and SVM for explainable biomedical image analysis.

Dataset: BCCD (Blood Cell Count and Detection) Dataset
Source: Kaggle - BCCD Dataset
Format: COCO annotations (.json) and JPEG images (train/test/valid splits)
Feature Extraction
Morphological and geometric descriptors computed from object masks:
Area, Perimeter, Eccentricity, Circularity, Aspect Ratio
Each detected object (cell) treated as one sample.
Annotation & Object Detection
COCO JSON parsed to extract bounding boxes for RBC, WBC, and Platelet.
Each cell visualized with bounding boxes for inspection.
Machine Learning Classification
Extracted features used to train a classical ML classifier:
Algorithms tested: Random Forest, SVM, Logistic Regression
Outputs class predictions for each detected object.
Evaluation Metrics
Accuracy, Precision, Recall, F1-score per cell type
Feature importance visualized for explainability
Visualization
Annotated image previews
Feature distribution plots (morphology across classes)
Feature importance charts
