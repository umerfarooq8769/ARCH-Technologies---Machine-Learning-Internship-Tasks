# ARCH Technologies - Machine Learning Internship Tasks

Official repository containing the projects and tasks completed during my Machine Learning internship at ARCH Technologies. This collection spans from basic classification to deep learning implementations.

---

🛠️ Detailed Tasks Overview
📧 Task 1: Email Spam Classification
Objective: Automatically scan and classify emails as either Spam or Ham (Legitimate).  

Dataset: spam.csv (handled with Latin-1 encoding and cleaned of extraneous columns).  

Workflow:

Data Cleaning: Dropped unnecessary columns and renamed headers for clarity.  

Text Preprocessing: Used TfidfVectorizer with English stop words removal and lowercase transformation to convert text into numerical features.  

Model: Implemented a MultinomialNB (Naïve Bayes) model, highly effective for NLP tasks.  

Evaluation: Metrics included Accuracy, Classification Report, and Confusion Matrix.  

Custom Prediction: Created a predict_email(msg) function for real-time testing of custom strings.  

🔢 Task 2: MNIST Digit Recognition
Objective: Identify and recognize handwritten digits (0-9) from images.  

Dataset: Official MNIST dataset loaded via TensorFlow Keras.  

Workflow:

Data Inspection: Manually inspected image samples using matplotlib to ensure data integrity.  

Architecture: Designed a Deep Neural Network using the TensorFlow Sequential API:  

Input Layer: Flatten layer to convert 28x28 images into 1D arrays.  

Hidden Layers: Two dense layers with 128 and 64 neurons respectively, using ReLU activation.  

Output Layer: 10 neurons for multi-class classification.  

Training: Optimized with the Adam optimizer and Sparse Categorical Crossentropy loss.  

Evaluation: Performance validated through accuracy_score, precision_score, f1_score, and a Confusion Matrix.  

🏠 Task 3: California Housing Price Prediction
Objective: Predict median house prices based on regional features like income, room count, and location.  

Workflow:

Imputation: Filled missing values in total_bedrooms using median values to stabilize the model.  

Exploratory Data Analysis (EDA): Used seaborn to visualize price distributions and correlations between income and house value.  

Model: Trained a Linear Regression model for continuous value prediction.  

Classification Binning: Post-processed continuous predictions into discrete categories (Low, Medium, High) to evaluate the model's accuracy in different price segments.  

🌸 Task 4: Iris Flower Classification
Objective: Classify three species of Iris flowers based on sepal and petal measurements.  

Workflow:

Visualization: Applied PCA (Principal Component Analysis) to reduce dimensionality and visualize clusters in a 2D plot.

Model: Utilized LinearRegression for classification by rounding continuous outputs to discrete class integers.

Metrics: Achieved final performance evaluation using accuracy_score.
