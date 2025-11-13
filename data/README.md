# Data Directory

Place your transaction data file in this directory.

## Required File

- **Fraud.csv**: Transaction data file containing the following columns:
  - `step`: Time step (hour)
  - `type`: Transaction type
  - `amount`: Transaction amount
  - `nameOrig`: Origin account identifier
  - `oldbalanceOrg`: Origin account balance before transaction
  - `newbalanceOrig`: Origin account balance after transaction
  - `nameDest`: Destination account identifier
  - `oldbalanceDest`: Destination account balance before transaction
  - `newbalanceDest`: Destination account balance after transaction
  - `isFraud`: Fraud indicator (target variable)
  - `isFlaggedFraud`: Flagged fraud indicator

## Note

Data files are excluded from git tracking for privacy and size reasons. If you need to share the dataset, consider using a data sharing platform or include a data download script in the repository.

