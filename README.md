# Future Placement Prediction Project

This project uses historical placement data to predict future student placements, average and highest packages, and visualizes trends for engineering branches. It leverages machine learning models and feature engineering for robust, interpretable predictions.

## Features
- Data cleaning and preprocessing (handles missing values, standardizes names)
- Feature engineering (max/min package, students placed per company, years since batch)
- Model training (Random Forest, Linear Regression)
- Prediction of average and highest package for future batches by branch
- Estimation of students placed using regression
- Visualizations: line, curve, scatter plots for historical and predicted data
- Jupyter notebook workflow for easy experimentation

## Folder Structure
```
data/
    2010-2014.csv
    2011-2015.csv
    ...
    2019-2023.csv
Placement_Prediction.ipynb
README.md
```

## How to Use
1. Place all historical placement CSV files in the `data/` folder.
2. Open `Placement_Prediction.ipynb` in Jupyter or VS Code.
3. Run each cell sequentially to:
    - Load and clean data
    - Engineer features
    - Train models
    - Make predictions for future batches (e.g., 2026-2030)
    - Visualize results
4. Review outputs and plots for insights and trends.

## Requirements
- Python 3.7+
- pandas, numpy, matplotlib, seaborn, scikit-learn
- Jupyter Notebook or VS Code

## Customization
- Add more CSVs to `data/` for additional years
- Adjust prediction years in the notebook
- Extend feature engineering or try other models

## Example Outputs
- Predicted average and highest package for each branch and future batch
- Estimated number of students placed in future years
- Trend graphs for historical and predicted placements

### Sample Output
```
Predicted Average Package for Batch 2026 by Branch:
  CIVIL: 3.85
  CSE: 4.12
  ET&T: 3.97
  IT: 4.05
  MECH: 3.90

Predicted Highest Package for Batch 2026 by Branch:
  CIVIL: 9.50
  CSE: 17.80
  ET&T: 13.10
  IT: 11.40
  MECH: 9.60

Estimated number of students placed in companies for Batch 2026: 95 (regression-based estimate)

Predicted Average Package for Batch 2030 by Branch:
  CIVIL: 4.10
  CSE: 4.45
  ET&T: 4.20
  IT: 4.30
  MECH: 4.15

Predicted Highest Package for Batch 2030 by Branch:
  CIVIL: 10.10
  CSE: 18.50
  ET&T: 13.80
  IT: 12.00
  MECH: 10.20

Estimated number of students placed in companies for Batch 2030: 99 (regression-based estimate)
```
## Author
Created by Yuvraj Singh

## License
This project is for educational purposes. Please cite if used for research or publication.
