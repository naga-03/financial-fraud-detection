# Financial Fraud Detection

A machine learning project for detecting fraudulent financial transactions using ensemble methods (Random Forest and XGBoost).

## 📋 Overview

This project implements a fraud detection system that analyzes transaction data to identify potentially fraudulent activities. The model uses feature engineering and ensemble learning techniques to achieve high accuracy in detecting fraud.

## 🎯 Key Features

- **Data Analysis**: Exploratory data analysis of transaction patterns
- **Feature Engineering**: Creation of meaningful features from transaction data
- **Ensemble Learning**: Combines Random Forest and XGBoost models
- **High Performance**: Achieves ROC-AUC > 0.99
- **Stratified K-Fold Cross-Validation**: Robust model evaluation

## 📊 Model Performance

- **Random Forest**: ROC-AUC = 0.9982, F1-Score = 0.9980
- **XGBoost**: ROC-AUC = 0.9991, F1-Score = 0.9966
- **Ensemble**: ROC-AUC = 0.9991, F1-Score = 0.9977

## 🚀 Setup

### Prerequisites

- Python 3.8 or higher
- pip or conda

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Financial fraud detection"
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On Linux/Mac
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Prepare the data:
   - Place your transaction data CSV file in the `data/` directory
   - Rename it to `Fraud.csv` (or update the path in the notebook)

## 📁 Project Structure

```
Financial fraud detection/
├── data/                   # Data files (not tracked in git)
│   └── Fraud.csv          # Transaction data
├── models/                 # Trained models (not tracked in git)
│   ├── rf_fold*.pkl       # Random Forest models
│   └── xgb_fold*.pkl      # XGBoost models
├── fraud_detection.ipynb  # Main notebook
├── requirements.txt       # Python dependencies
├── README.md             # This file
└── .gitignore            # Git ignore rules
```

## 📖 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook fraud_detection.ipynb
```

2. Update the data path in Cell 1 if needed:
```python
df = pd.read_csv("data/Fraud.csv")
```

3. Run all cells to:
   - Load and explore the data
   - Perform feature engineering
   - Train the models
   - Evaluate performance
   - Generate visualizations

## 🔍 Dataset

The dataset contains the following features:
- `step`: Time step (hour)
- `type`: Transaction type (CASH_IN, CASH_OUT, DEBIT, PAYMENT, TRANSFER)
- `amount`: Transaction amount
- `nameOrig`: Origin account identifier
- `oldbalanceOrg`: Origin account balance before transaction
- `newbalanceOrig`: Origin account balance after transaction
- `nameDest`: Destination account identifier
- `oldbalanceDest`: Destination account balance before transaction
- `newbalanceDest`: Destination account balance after transaction
- `isFraud`: Fraud indicator (target variable)
- `isFlaggedFraud`: Flagged fraud indicator

## 🎓 Methodology

### Data Cleaning
- No missing values found
- Outlier analysis performed
- Multi-collinearity checked

### Feature Engineering
- Transaction amount features (log amount, ratios)
- Balance consistency features (deltas, mismatches)
- Binary fraud indicators
- Temporal features (day, hour)

### Model Training
- **Random Forest**: Balanced class weights
- **XGBoost**: Scale positive weight for class imbalance
- **Ensemble**: Average predictions from both models
- **Cross-Validation**: 5-fold stratified K-fold

### Key Findings
- Fraud occurs only in TRANSFER and CASH_OUT transactions
- Balance inconsistencies are strong fraud indicators
- High transaction amounts correlate with fraud
- Temporal patterns exist in fraudulent transactions

## 📈 Results

The ensemble model achieves:
- **Precision**: 99.94%
- **Recall**: 99.61%
- **F1-Score**: 99.77%
- **ROC-AUC**: 99.91%

## 🔒 Prevention Recommendations

1. **Real-time Monitoring**: Deploy model as a live scoring service
2. **Threshold-based Alerts**: Flag high-risk transactions for review
3. **Velocity Checks**: Monitor transaction frequency and size
4. **Multi-factor Verification**: Extra authentication for high-value transfers
5. **Continuous Retraining**: Regular model updates with new data

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

Financial Fraud Detection Project

## 🙏 Acknowledgments

- Dataset: Financial transaction fraud dataset
- Libraries: pandas, scikit-learn, xgboost, matplotlib, seaborn

## 📧 Contact

For questions or issues, please open an issue in the repository.

