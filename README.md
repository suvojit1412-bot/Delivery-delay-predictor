# E-Commerce Shipping & Delivery Delay Prediction
### Machine Learning Project (PBL)

## Academic Information

- **University:** Brainware University
- **Course:** BCA (MAWT)
- **Student Name:** Swarnali Dhali
- **Student Code:** BWU/BCM/24/001
- **Subject:** Machine Learning
- **Project Type:** Project-Based Learning (PBL)
- **Project Topic:** E-Commerce Shipping and Delivery Delay Prediction

---

## 1. Project Overview

The E-Commerce Shipping and Delivery Delay Prediction project uses Machine Learning to predict whether an e-commerce order is likely to be delivered late or on time.

Delivery delays can affect customer satisfaction and business performance. This project analyzes different order-related factors, such as shipment mode, warehouse location, product weight, discount offered, customer ratings, and previous purchases.

A Random Forest Classification model is trained using these factors to estimate the probability of delivery delays.

The project also provides an interactive prediction simulator where users can enter order details and receive a delivery delay risk prediction.

## 2. Project Objectives

- Predict whether an e-commerce order is likely to be delayed.
- Analyze factors that may influence delivery delays.
- Apply data cleaning and preprocessing techniques.
- Train a Random Forest classification model.
- Evaluate model performance using classification metrics.
- Build an interactive interface for testing new orders.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| KaggleHub | Dataset downloading |
| IPyWidgets | Interactive prediction interface |
| Jupyter Notebook | Development environment |

## 4. Dataset Information

**Dataset:** E-Commerce Shipping Data

**Source:** [Kaggle – E-Commerce Shipping Data](https://www.kaggle.com/datasets/prachi13/e-commerce-shipping-data)

The project automatically downloads the dataset using KaggleHub.

If the dataset cannot be downloaded, the program generates a synthetic shipping dataset containing 6,000 records so that the workflow can still be demonstrated.

### Dataset Features

| Feature | Description |
|---|---|
| Warehouse_block | Warehouse location |
| Mode_of_Shipment | Shipment method |
| Customer_care_calls | Number of customer support calls |
| Customer_rating | Customer rating |
| Cost_of_the_Product | Product cost |
| Prior_purchases | Number of previous purchases |
| Product_importance | Product priority level |
| Gender | Customer gender |
| Discount_offered | Discount percentage |
| Weight_in_gms | Product weight in grams |
| Reached.on.Time_Y.N | Original delivery status |

The `ID` column is removed during preprocessing because it is not required for prediction.

## 5. Data Preprocessing

The following preprocessing steps are performed:

1. Duplicate records are removed.
2. The unnecessary ID column is dropped.
3. The target variable is converted into binary classification:
   - `0` = On Time
   - `1` = Delayed
4. Numerical and categorical features are identified separately.
5. The dataset is divided into training and testing sets using an 80:20 ratio.
6. Missing numerical values are handled using median imputation.
7. Missing categorical values are handled using most-frequent imputation.
8. Numerical features are standardized using StandardScaler.
9. Categorical features are converted into numerical form using OneHotEncoder.

## 6. Machine Learning Algorithm

### Random Forest Classifier

This project uses the Random Forest Classification algorithm.

Random Forest is an ensemble learning algorithm that combines predictions from multiple decision trees to produce a final prediction.

**Model Configuration:**

- Number of Estimators: 200
- Maximum Tree Depth: 12
- Class Weight: Balanced
- Random State: 42

The model is trained using the preprocessed training dataset and evaluated on unseen testing data.

## 7. Model Evaluation

The model's performance is evaluated using the following metrics:

- **Precision:** Measures how many predicted delayed orders are actually delayed.
- **Recall:** Measures how many actual delayed orders are correctly identified.
- **F1-Score:** Provides a balance between precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between the two classes.
- **PR-AUC:** Evaluates precision and recall performance.

A classification report and confusion matrix are also generated to understand prediction performance.

## 8. Interactive Delivery Delay Prediction

The project includes an interactive simulator built using IPyWidgets.

Users can select or enter:

- Warehouse Block
- Shipment Mode
- Product Importance
- Product Cost
- Discount Offered
- Product Weight
- Customer Support Calls
- Previous Purchases
- Customer Rating
- Delay Alert Cutoff

After clicking **Predict Delay Risk**, the trained model calculates the probability of delivery delay.

The result displays:

- Predicted delay probability.
- Selected alert threshold.
- High Delay Risk or On-Time Likely status.

This makes it possible to test different order scenarios without manually running the prediction code.

## 9. Project Workflow

1. Download or generate the shipping dataset.
2. Load and inspect the dataset.
3. Clean and preprocess the data.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets.
6. Apply numerical and categorical preprocessing.
7. Train the Random Forest classifier.
8. Evaluate the model using performance metrics.
9. Generate a confusion matrix.
10. Use the interactive simulator to predict delivery delay risk.

## 10. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/SwarnaliDhali/E-COMMERCE-SHIPPING-DELAY-PREDICTION.git
```

### Step 2: Open the Project

Open the project folder and launch the Jupyter Notebook.

### Step 3: Install Dependencies

```bash
pip install kagglehub pandas numpy scikit-learn matplotlib seaborn ipywidgets
```

### Step 4: Run the Notebook

Execute the notebook cells in order.

The notebook will automatically attempt to download the dataset, train the model, evaluate its performance, and display the interactive prediction simulator.

## 11. Repository Structure

```text
E-Commerce-Shipping-Delay-Prediction/
│
├── shipping_delay_prediction.ipynb
│
└── README.md
```

## 12. Conclusion

This project demonstrates how Machine Learning can be used to analyze e-commerce shipping information and predict potential delivery delays.

By applying data preprocessing, Random Forest classification, and model evaluation techniques, the system estimates delivery delay risk based on order-related information.

The interactive simulator makes the project easier to demonstrate and allows users to experiment with different order conditions.

---

**Developed by:** Swarnali Dhali  
**Student Code:** BWU/BCM/24/001  
**Course:** BCA (MAWT)  
**University:** Brainware University  
**Project:** Machine Learning PBL
