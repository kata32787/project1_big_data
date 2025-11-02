
# **MSCS_634 Project Deliverable 1: Data Collection, Cleaning, and Exploration**

## **Dataset Summary**
For this project, I used the **Breast Cancer dataset**, which contains information about 4024 breast cancer patients. The dataset has 16 columns, with both numerical and categorical features. Key attributes include `Age`, `Tumor Size`, `Estrogen Status`, `Survival Months`, and `Status`. These attributes are essential for understanding factors like tumor size, cancer stage, and patient survival.

The dataset is well-suited for this project, as it provides an opportunity to apply various data mining techniques, such as data cleaning, exploratory data analysis (EDA), and feature engineering. This dataset meets the requirement of having at least 8-10 attributes and more than 500 records, making it ideal for the analysis.

## **Key Insights from Data Exploration**
The following insights were gained from the exploratory data analysis:

1. **Tumor Size Distribution**:
   - The histogram of `Tumor Size` revealed a right-skewed distribution, indicating that most tumors were smaller, which suggests early detection in the dataset.

2. **Age and Tumor Size Relationship**:
   - The scatter plot between `Age` and `Tumor Size` showed a positive correlation, suggesting that older patients tend to have larger tumors, but the relationship was not perfectly linear.

3. **Estrogen Status and Tumor Size**:
   - The box plot revealed that patients with positive estrogen status generally had smaller tumors, providing useful information for classification and prediction models.

## **Data Cleaning Steps**
The following data cleaning steps were performed to prepare the dataset for analysis:

1. **Handling Missing Values**:
   - The dataset had no missing values, so no imputation was needed.

2. **Removing Duplicates**:
   - Duplicate rows were removed to ensure the dataset had unique records. The dataset initially contained 4024 rows, and after removing duplicates, it had 4023 rows.

3. **Outlier Removal**:
   - Outliers in the `Tumor Size` feature were detected using the Interquartile Range (IQR) method and were removed. This resulted in a dataset with 3801 rows, removing extreme outlier values that could skew the analysis.

4. **Data Scaling**:
   - The `Tumor Size` feature was scaled using Min-Max scaling, transforming the values into a range between 0 and 1. This normalization is essential for machine learning models that are sensitive to feature scales.

## **Challenges Encountered and Solutions**
- **Handling Outliers**: One of the challenges was identifying and handling outliers in the `Tumor Size` feature. After applying the IQR method, I removed extreme outliers that would have distorted the analysis. This step was crucial for ensuring the accuracy of subsequent models.

- **Feature Scaling**: Another challenge was scaling the `Tumor Size` feature to ensure that it was on the same scale as other features for machine learning algorithms. I used Min-Max scaling to transform the values appropriately.
