# 🎓 3-Support-Vector-Machine - SVM-Based Student Performance Prediction

## 📋 Project Overview
3-Support-Vector-Machine is a comprehensive and easy-to-use Support Vector Machine (SVM) implementation in Python for student performance classification. Built with clean architecture and visual analytics, it includes binary classification, hyperplane visualization, margin analysis, and support vector identification. The system supports CSV data upload, automatic preprocessing, real-time visualization, and prediction capabilities with extensive evaluation metrics.

## 🎯 Objectives
- Classify student performance into high and low categories based on study hours
- Implement linear SVM with optimal decision boundary separation
- Visualize hyperplane, margins, and support vectors for model interpretability
- Provide comprehensive evaluation metrics (accuracy, confusion matrix, classification report)
- Enable predictions on new student data with trained model
- Support flexible threshold customization for different classification criteria

## 📊 Dataset Information
| Attribute | Details |
|-----------|---------|
| **Input Format** | CSV file with Hours and Scores columns |
| **Features** | Study hours (continuous numerical feature) |
| **Target Variable** | Binary classification (1 = High Score, 0 = Low Score) |
| **Classification Threshold** | Mean score (automatically calculated, configurable) |
| **Data Split** | 80% training, 20% testing (random_state=42) |
| **Processing** | Automatic normalization, column standardization, label creation |

## 🔧 Technical Implementation

### 📌 Model Architecture
- **Algorithm**: Support Vector Machine (SVM) with linear kernel
- **Kernel Type**: Linear kernel for optimal hyperplane in 1D feature space
- **Hyperparameters**: C=1.0 (regularization parameter for margin-error tradeoff)
- **Decision Function**: w·x + b = 0 (optimal separating hyperplane)
- **Optimization Goal**: Maximize margin width between classes
- **Support Vectors**: Critical boundary-defining data points automatically identified

### 🧹 Data Preprocessing
**Preprocessing Pipeline:**
- CSV file upload via Google Colab interface
- Column name cleaning (whitespace removal and standardization)
- Feature renaming: 'Hours' → 'hours_studied', 'Scores' → 'score'
- Binary label creation using mean threshold
- Feature extraction (X) and target preparation (y)
- Train-test split with stratified sampling

### ⚙️ Training Architecture
**SVM Training Process:**
1. **Data Loading**: Upload CSV and automatic dataframe creation
2. **Preprocessing**: Clean columns, create binary classification labels
3. **Train-Test Split**: 80-20 split with reproducible random state
4. **Model Training**: 
   - Fit linear SVM to maximize margin
   - Identify support vectors on decision boundary
   - Calculate optimal weight vector and bias term
5. **Prediction**: Generate predictions on test set
6. **Evaluation**: Calculate accuracy, confusion matrix, classification report

### 📊 Training Features
**Evaluation Metrics:**
- Accuracy score for overall classification performance
- Confusion matrix showing TP, TN, FP, FN distribution
- Classification report with precision, recall, F1-score per class
- Support vector count and identification

**Visualization Components:**
- Scatter plot of all data points (hours vs classification label)
- Red decision boundary (hyperplane) visualization
- Green margin lines (+1 and -1 boundaries)
- Orange-highlighted support vectors
- Complete geometric SVM interpretation

## 📈 Visualizations
- **Decision Boundary**: Optimal separating hyperplane (red line)
- **Margin Visualization**: Upper and lower margins showing SVM confidence region
- **Support Vectors**: Critical data points highlighted in orange
- **Data Distribution**: Complete scatter plot with class labels
- **Geometric Interpretation**: Full visual representation of SVM classification

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Google Colab environment (recommended for file upload)
- Required libraries: pandas, numpy, matplotlib, scikit-learn

### Installation
1. Clone the repository:
```bash
git clone https://github.com/zain-cs/3-Support-Vector-Machine.git
cd 3-Support-Vector-Machine
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib scikit-learn
```

### Dataset Setup
Prepare CSV file with this format:
```
Hours,Scores
2.5,21
5.1,47
3.2,27
8.5,75
3.5,30
1.5,16
7.8,69
```

### Running the Classifier
Execute the Python script in Google Colab:
```python
python svm_student_classifier.py
```

This will:
- Prompt for CSV file upload
- Automatically preprocess and create binary labels
- Train linear SVM classifier
- Display evaluation metrics and classification report
- Visualize decision boundary with margins and support vectors
- Generate sample prediction for custom input

## 📊 Usage Examples

### Basic Training and Evaluation
```python
# Upload CSV and run complete pipeline
# Automatic: data loading, preprocessing, training, evaluation, visualization
uploaded = files.upload()
filename = list(uploaded.keys())[0]
df = pd.read_csv(filename)
```

### Custom Classification Threshold
```python
# Use custom threshold instead of mean
threshold = 50  # Custom score threshold
df['high_score'] = (df['score'] > threshold).astype(int)
```

### Predict New Student Performance
```python
# Predict for new student with specific study hours
hours = np.array([[6.5]])  # 6.5 hours studied
predicted_class = model.predict(hours)
print(f"Predicted Class: {predicted_class[0]} (1=High, 0=Low)")
```

### Different Kernel Functions
```python
# Try RBF kernel for non-linear boundaries
model = SVC(kernel='rbf', C=1.0, gamma='scale')
model.fit(X_train, y_train)
```

### Adjust Regularization Parameter
```python
# Modify C for different margin flexibility
model = SVC(kernel='linear', C=0.5)  # Softer margin (more errors allowed)
model = SVC(kernel='linear', C=10.0)  # Harder margin (fewer errors allowed)
```

### Multiple Feature Prediction
```python
# Extend to multiple features
X = df[['hours_studied', 'attendance', 'homework_completion']]
y = df['high_score']
model.fit(X_train, y_train)
```

## 🔮 Future Enhancements
- Multi-feature classification with attendance, assignments, and test scores
- Non-linear kernel support (RBF, polynomial) for complex decision boundaries
- Cross-validation for robust model evaluation and hyperparameter tuning
- Grid search for optimal C and gamma parameter selection
- Multi-class classification for grade categories (A, B, C, D, F)
- Web interface with Flask/Streamlit for interactive predictions
- Model persistence with joblib for deployment and reuse
- ROC curve and AUC visualization for performance analysis
- Comparison with other classifiers (Logistic Regression, Random Forest, Neural Networks)
- Feature importance analysis and SHAP value visualization

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 🙌 Acknowledgments
- **scikit-learn** for powerful machine learning toolkit
- **pandas** for efficient data manipulation
- **matplotlib** for comprehensive visualization capabilities
- **SVM Theory** by Vapnik for foundational algorithm research
- Google Colab for accessible cloud computing platform
- Open source community for continuous support and inspiration

## 📞 Contact
Zain - [GitHub Profile](https://github.com/zain-cs)

Project Link: [https://github.com/zain-cs/3-Support-Vector-Machine](https://github.com/zain-cs/3-Support-Vector-Machine)

⭐ Star this repository if you found it helpful!