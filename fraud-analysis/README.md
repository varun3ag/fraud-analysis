# Fraud Detection & Analysis Project

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange)
![License](https://img.shields.io/badge/License-MIT-green)

A machine learning project for detecting and analyzing fraudulent transactions using multiple classification algorithms. This project implements Decision Trees, Naive Bayes, Random Forest, SVM, and AdaBoost classifiers with comprehensive data preprocessing and model evaluation.

## 🎯 Project Overview

This project provides:
- **Data Preprocessing**: Cleaning, feature engineering, and exploratory data analysis
- **Multiple Models**: Comparison of 5+ ML algorithms for fraud detection
- **Model Evaluation**: Detailed performance metrics, confusion matrices, and classification reports
- **Production Ready**: Trained models saved as pickle files for deployment

### Models Implemented
- ✅ Decision Tree Classifier
- ✅ Naive Bayes Classifier  
- ✅ Random Forest Classifier
- ✅ Support Vector Machine (SVM)
- ✅ AdaBoost Classifier

## 📁 Project Structure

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

## 🚀 Quick Start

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

## 📊 Dataset

The project includes:
- **y_train.csv**: Training dataset with labels
- **y_test.csv**: Test dataset with labels

Training/test split is already preprocessed for model evaluation.

## 🔍 Notebook Descriptions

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

## 📈 Model Performance Metrics

Models are evaluated using:
- **Accuracy**: Overall correctness of predictions
- **Precision**: True positives / (True positives + False positives)
- **Recall**: True positives / (True positives + False negatives)
- **F1-Score**: Harmonic mean of precision and recall
- **Confusion Matrix**: Visual breakdown of predictions
- **ROC-AUC**: Area under the receiver operating characteristic curve

## 📚 Dependencies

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

## 💾 Using Trained Models

Trained models are saved as `.pkl` files and can be loaded for predictions:

```python
import pickle

# Load a trained model
with open('models/RandomForestClassifier_model.pkl', 'rb') as f:
    model = pickle.load(f)

# Make predictions
predictions = model.predict(X_new)
```

## 🛠️ Configuration

### Git LFS for Large Files (Optional)
If using model files over 100MB, enable Git LFS:

```bash
git lfs install
git lfs track "*.pkl"
git add .gitattributes
git commit -m "Enable Git LFS for model files"
```

## 🔐 Privacy & Security

⚠️ **Important**: This repository contains:
- ✅ Safe to share: Notebooks and code
- ✅ Safe to share: Preprocessed labels
- ⚠️ Review before sharing: Full transaction data (if any)

No sensitive personal information (PII) is included by default.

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

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit with clear messages (`git commit -m "Add feature"`)
5. Push to the branch (`git push origin feature/improvement`)
6. Open a Pull Request

## ⚙️ System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Python | 3.7 | 3.9+ |
| RAM | 4 GB | 8 GB+ |
| Disk Space | 500 MB | 1 GB+ |
| OS | Windows/Mac/Linux | Any |

## 🐛 Troubleshooting

**Issue**: ModuleNotFoundError when running notebooks
- **Solution**: Make sure you've installed requirements: `pip install -r requirements.txt`

**Issue**: Jupyter kernel not found
- **Solution**: Install Jupyter kernel: `python -m ipykernel install --user`

**Issue**: Model files are too large
- **Solution**: Use Git LFS or store models in cloud storage

## 📞 Support

- 📖 Check the notebooks for examples
- 🐛 Report issues using GitHub Issues
- 💬 Ask questions in Discussions tab

## 📜 License

This project is licensed under the MIT License - see the `LICENSE` file for details.

## 👏 Acknowledgments

- scikit-learn documentation and examples
- Jupyter community for interactive computing
- Data Science best practices from Kaggle

## 📅 Project Timeline

- **Started**: 2025
- **Last Updated**: March 2025
- **Version**: 1.0.0

---

## 🌟 If you find this helpful, please ⭐ star the repository!

Happy fraud detecting! 🚀
