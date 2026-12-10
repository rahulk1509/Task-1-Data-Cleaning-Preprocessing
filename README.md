# Task 1: Data Cleaning and Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset to prepare it for machine learning. The goal is to identify and handle missing values, remove irrelevant features, encode categorical variables, and prepare a clean dataset for further analysis and model development.

## Dataset
- **Dataset:** Titanic Dataset
- **Source:** Kaggle
- **Total Records:** 891
- **Total Features:** 12

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Tasks Performed

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the Titanic dataset using Pandas.

### 2. Data Exploration
- Examined the dataset using `head()`, `info()`, and `describe()`.
- Identified missing values.
- Analysed numerical and categorical features.

### 3. Handling Missing Values
- Replaced missing values in the `Age` column using the median.
- Replaced missing values in the `Embarked` column using the mode.
- Dropped the `Cabin` column because it contained a large number of missing values.

### 4. Encoding Categorical Variables
- Converted the `Sex` column into numerical values:
  - Male → 0
  - Female → 1
- Applied one-hot encoding to the `Embarked` column.

### 5. Data Validation
- Verified that missing values were handled.
- Checked the transformed dataset.

### 6. Exporting Cleaned Data
- Saved the preprocessed dataset as `cleaned_titanic.csv` in the `output` directory.

## Project Structure

```text
Task-1-Data-Cleaning-Preprocessing/
│
├── dataset/
│   └── Titanic-Dataset.csv
│
├── notebooks/
│   └── Data-Preprocessing.ipynb
│
├── output/
│   └── cleaned_titanic.csv
│
├── README.md
└── requirements.txt
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/rahulk1509/Task-1-Data-Cleaning-Preprocessing.git
```

### 2. Navigate to the Project Directory

```bash
cd Task-1-Data-Cleaning-Preprocessing
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

```bash
jupyter notebook
```

Open `notebooks/Data-Preprocessing.ipynb` to view and execute the preprocessing steps.

## Output
The cleaned dataset is available at:

`output/cleaned_titanic.csv`

## Learning Outcomes
- Understanding dataset exploration and analysis.
- Handling missing values using statistical techniques.
- Understanding mean, median, and mode imputation.
- Encoding categorical variables.
- Preparing datasets for machine learning workflows.

---

**Project:** AI/ML Internship – Task 1  
**Author:** Rahul K
