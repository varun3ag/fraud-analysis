# Fraud Detection & Analysis Project

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A machine learning project for detecting and analyzing fraudulent transactions using multiple classification algorithms. This project implements Decision Trees, Naive Bayes, Random Forest, SVM, and AdaBoost classifiers with comprehensive data preprocessing and model evaluation.

## Project Overview

This project provides:
- **Data Preprocessing**: Cleaning, feature engineering, and exploratory data analysis
- **Multiple Models**: Comparison of 5+ ML algorithms for fraud detection
- **Model Evaluation**: Detailed performance metrics, confusion matrices, and classification reports
- **Production Ready**: Trained models saved as pickle files for deployment

### Models Implemented
- Decision Tree Classifier
- Naive Bayes Classifier  
- Random Forest Classifier
- Support Vector Machine (SVM)
- AdaBoost Classifier

## Project Structure

```
fraud-analysis/
├── notebooks/
│   ├── preprocessing_file.ipynb          # Data cleaning & EDA
│   ├── model_training_file.ipynb         # Model training & comparison
│   └── Fraud_Analysis_Project.ipynb      # Complete pipeline
├── data/
│   ├── y_train.csv                       # Training labels
│   └── y_test.csv                        # Test labels
├── models/                               # Trained ML models (.pkl files)
├── src/                                  # Reusable Python modules
├── .gitignore                            # Git ignore patterns
├── .gitattributes                        # Git LFS configuration
├── requirements.txt                      # Python dependencies
├── LICENSE                               # MIT License
└── README.md                             # This file
```

## Quick Start

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/fraud-analysis.git
cd fraud-analysis
```

2. **Create a virtual environment** (recommended)
```bash
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Launch Jupyter Notebooks**
```bash
jupyter notebook
```

Then open:
- `notebooks/preprocessing_file.ipynb` - Start here for data exploration
- `notebooks/model_training_file.ipynb` - Train and evaluate models
- `notebooks/Fraud_Analysis_Project.ipynb` - Full pipeline

## Dataset

The project includes:
- **y_train.csv**: Training dataset with labels
- **y_test.csv**: Test dataset with labels

Training/test split is already preprocessed for model evaluation.

## Notebook Descriptions

### 1. preprocessing_file.ipynb
- Load and explore the dataset
- Handle missing values and outliers
- Feature scaling and normalization
- Exploratory Data Analysis (EDA)
- Data visualization

### 2. model_training_file.ipynb
- Split data into train/test sets
- Train 5+ classification models
- Hyperparameter tuning
- Model performance comparison
- Save trained models as pickle files

### 3. Fraud_Analysis_Project.ipynb
- End-to-end fraud detection pipeline
- Data preprocessing → Model training → Evaluation
- Detailed confusion matrices and classification reports
- Recommendations and insights

## Model Performance Metrics

Models are evaluated using:
- **Accuracy**: Overall correctness of predictions
- **Precision**: True positives / (True positives + False positives)
- **Recall**: True positives / (True positives + False negatives)
- **F1-Score**: Harmonic mean of precision and recall
- **Confusion Matrix**: Visual breakdown of predictions
- **ROC-AUC**: Area under the receiver operating characteristic curve

## Dependencies

All required packages are listed in `requirements.txt`:

```
pandas>=1.3.0          # Data manipulation
numpy>=1.20.0          # Numerical computing
scikit-learn>=1.0.0    # Machine learning algorithms
matplotlib>=3.4.0      # Data visualization
seaborn>=0.11.0        # Statistical visualization
mlxtend>=0.20.0        # ML extensions (confusion matrix plotting)
jupyter>=1.0.0         # Interactive notebooks
ipython>=7.0.0         # Enhanced Python shell
```

**Install all at once:**
```bash
pip install -r requirements.txt
```

## Using Trained Models

Trained models are saved as `.pkl` files and can be loaded for predictions:

```python
import pickle

# Load a trained model
with open('models/RandomForestClassifier_model.pkl', 'rb') as f:
    model = pickle.load(f)

# Make predictions
predictions = model.predict(X_new)
```


## 📝 Usage Examples

### Basic Model Training
```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

# Train model
rf_model = RandomForestClassifier(n_estimators=100, random_state=42)
rf_model.fit(X_train, y_train)

# Evaluate
accuracy = rf_model.score(X_test, y_test)
print(f"Accuracy: {accuracy:.4f}")
```

### Generate Classification Report
```python
from sklearn.metrics import classification_report

predictions = rf_model.predict(X_test)
print(classification_report(y_test, predictions))
```

## 📜 License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## 👏 Acknowledgments

- scikit-learn documentation and examples
- Jupyter community for interactive computing
- Data Science best practices from Kaggle

