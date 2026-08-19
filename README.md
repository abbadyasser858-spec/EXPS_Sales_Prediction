# Sales Prediction using Python

## Project Overview

This project predicts future sales revenue based on marketing factors including advertising spend, marketing budget, target customer segment, and sales channel.

The analysis demonstrates how machine learning can forecast sales and identify key drivers of revenue, providing actionable insights for business strategy and marketing optimization.

## Dataset

The marketing dataset contains information about:
- **Marketing Budget**: Total marketing investment in USD
- **Advertising Spend**: Online advertising expenditure
- **Customer Segment**: Type of customers (Enterprise, SMB, Individual, etc.)
- **Sales Channel**: Sales platform (Direct, Online, Retail, etc.)
- **Customer Satisfaction**: Customer satisfaction scores
- **Website Traffic**: Number of website visitors
- **Social Media Followers**: Social media engagement metrics
- **Sales Revenue**: Target variable - actual sales in USD

**Dataset Characteristics:**
- Multiple marketing and customer metrics
- Mix of categorical and numerical features
- Time-based data with seasonal patterns
- Real-world business data

## Project Structure

```
EXPS_Task4_Sales_Prediction/
├── sales_prediction.ipynb        # Main Jupyter notebook
├── dataset/                      # Folder for dataset
│   └── marketing.csv            # Marketing and sales data
├── results/                      # Output visualizations
│   ├── 01_data_exploration.png
│   ├── 02_model_comparison.png
│   ├── 03_predictions.png
│   └── 04_feature_importance.png
├── README.md                     # This file
├── requirements.txt              # Python dependencies
├── .gitignore                    # Git ignore file
└── LICENSE                       # Project license
```

## Analysis Sections

### 1. Data Loading and Cleaning
- Load marketing dataset
- Check for missing values and duplicates
- Handle data quality issues
- Convert data types appropriately

### 2. Data Exploration
- Visualize feature distributions
- Analyze relationships between features and sales
- Identify patterns and trends
- Explore seasonal effects if present

### 3. Feature Preparation
- Encode categorical variables
- Handle missing values
- Create new features (time-based if applicable)
- Prepare features for modeling

### 4. Train-Test Split and Scaling
- Split data into 80% training and 20% testing
- Scale features using StandardScaler
- Ensure consistent scaling across train and test sets

### 5. Model Training
Train 5 different regression models:
- **Linear Regression**: Simple linear relationship between features and sales
- **Ridge Regression**: Linear model with L2 regularization to prevent overfitting
- **Lasso Regression**: Linear model with L1 regularization for feature selection
- **Polynomial Regression**: Captures non-linear patterns with degree 2 polynomials
- **Random Forest**: Ensemble tree-based model for complex non-linear relationships

### 6. Model Evaluation
Calculate performance metrics for each model:
- **MSE (Mean Squared Error)**: Average squared prediction error
- **RMSE (Root Mean Squared Error)**: Error in dollars, same units as sales
- **MAE (Mean Absolute Error)**: Average absolute prediction error
- **R² Score**: Coefficient of determination, 0-1 scale (higher is better)

### 7. Model Comparison
- Compare all models on test data
- Identify best performing model
- Visualize performance differences
- Analyze trade-offs between models

### 8. Predictions Analysis
- Show actual vs predicted sales
- Analyze prediction errors (residuals)
- Identify where model performs best/worst
- Calculate average prediction error in dollars

### 9. Feature Importance
- Identify which marketing factors most influence sales
- Rank features by importance
- Visualize top 10 drivers of sales revenue
- Extract business insights from feature relationships

## Key Findings

### Model Performance
Different regression models capture sales patterns differently based on:
- Linear relationships vs non-linear patterns
- Feature interactions and complexity
- Regularization strength
- Ensemble methods combining multiple trees

### Feature Importance
Analysis reveals which marketing factors most strongly drive sales:
- Advertising spend typically shows high correlation
- Customer segment influences purchase behavior
- Sales channel affects revenue outcomes
- Marketing budget allocation impacts results

### Business Insights
The analysis provides actionable recommendations for:
- Optimizing marketing spend across channels
- Targeting high-value customer segments
- Allocating budget to most effective campaigns
- Forecasting revenue for business planning

## Visualizations

### 1. Data Exploration (01_data_exploration.png)
Scatter plots showing relationship between key marketing factors and sales revenue.
- Shows feature importance visually
- Identifies linear vs non-linear patterns
- Reveals outliers and data characteristics

### 2. Model Comparison (02_model_comparison.png)
Two-part visualization comparing model performance:
- **Left**: R² scores (higher = better prediction, max = 1.0)
- **Right**: RMSE values in dollars (lower = better)
- Red bar indicates best model

### 3. Predictions Analysis (03_predictions.png)
Two-part analysis of best model's predictions:
- **Left**: Scatter plot of actual vs predicted sales
  - Points on diagonal = perfect predictions
  - Points off diagonal = prediction errors
- **Right**: Residual plot showing prediction errors
  - Points near zero line = accurate predictions
  - Pattern reveals model strengths/weaknesses

### 4. Feature Importance (04_feature_importance.png)
Bar chart of top 10 most important features for sales prediction:
- Shows which marketing factors matter most
- Enables focused optimization efforts
- Provides business strategy insights

## How to Use

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/EXPS_Task4_Sales_Prediction.git
cd EXPS_Task4_Sales_Prediction
```

2. Create virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running the Analysis

1. Add your marketing dataset to `dataset/` folder as `marketing.csv`
   - Required columns: marketing_budget_usd, ad_spend_online_usd, customer_segment, sales_channel, sales_revenue_usd
   - Optional: other marketing metrics like website_traffic, social_media_followers, customer_satisfaction_score

2. Start Jupyter:
```bash
jupyter notebook
```

3. Open `sales_prediction.ipynb`

4. Run all cells to:
   - Load and explore data
   - Prepare features
   - Train all 5 models
   - Evaluate performance
   - Generate visualizations
   - Display feature importance

### Expected Output

When notebook runs successfully:
- Dataset statistics and information displayed
- Data exploration visualizations shown
- 5 models trained and evaluated
- Performance comparison table displayed
- 4 PNG files saved to results/ folder
- Best model identified
- Feature importance analysis shown
- Business insights presented

## Dependencies

See `requirements.txt` for complete list. Main packages:
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **scikit-learn**: Machine learning algorithms
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **jupyter**: Interactive notebooks

## Model Explanations

### Linear Regression
- Finds best-fit line through data
- Simple and interpretable
- Assumes linear relationship between features and sales
- Fast to train and make predictions

### Ridge Regression
- Linear model with L2 regularization penalty
- Shrinks coefficients of less important features
- Prevents overfitting
- Useful when many features are somewhat important

### Lasso Regression
- Linear model with L1 regularization penalty
- Can set unimportant coefficients to exactly zero
- Performs automatic feature selection
- Useful when only few features truly matter

### Polynomial Regression
- Creates polynomial features (degree 2)
- Captures curved relationships
- Can model feature interactions
- More flexible than linear regression
- Risk of overfitting with high degrees

### Random Forest
- Ensemble of decision trees
- Each tree trained on random subset of data
- Predictions average across all trees
- Handles non-linear patterns well
- Provides feature importance scores
- Generally most accurate but less interpretable

## Conclusions

This sales prediction analysis demonstrates:

1. **Multiple Approaches**: Different models work for different types of patterns
2. **Data Drives Decisions**: ML improves forecast accuracy vs manual estimates
3. **Feature Analysis**: Understanding what drives sales enables better strategy
4. **Model Selection**: Ensemble methods often outperform simple linear models
5. **Actionable Insights**: ML provides specific recommendations for optimization

## Practical Applications

This type of analysis supports:
- **Sales Forecasting**: Predict revenue based on marketing plans
- **Budget Optimization**: Allocate budget to highest-ROI channels
- **Campaign Planning**: Identify highest-impact marketing initiatives
- **Scenario Analysis**: Model impact of different marketing strategies
- **Resource Allocation**: Focus efforts on key revenue drivers
- **Performance Monitoring**: Track if predictions match actual results

## Internship Requirements Met

✓ Predicted future sales based on marketing factors  
✓ Used Python for data cleaning and exploration  
✓ Prepared data through transformation and feature selection  
✓ Used regression models to forecast sales  
✓ Analyzed how advertising spend impacts sales  
✓ Delivered actionable insights for business marketing strategy  
✓ Created professional visualizations  
✓ Provided complete documentation  

## Key Statistics

- **Target Variable**: Sales Revenue USD
- **Number of Samples**: [Dataset size]
- **Training Samples**: ~80% of data
- **Testing Samples**: ~20% of data
- **Number of Features**: [Feature count after preparation]
- **Models Trained**: 5 different regression algorithms
- **Evaluation Metrics**: MSE, RMSE, MAE, R²

## Author

Created for EXPS Nexus Data Science Internship

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

EXPS Nexus
- Website: www.exps.tech
- Email: hr@expsdz.com
- WhatsApp: +213 551 283 656

## References

- Scikit-learn Documentation: https://scikit-learn.org/
- Pandas Documentation: https://pandas.pydata.org/
- Matplotlib Documentation: https://matplotlib.org/
- Machine Learning Basics: https://en.wikipedia.org/wiki/Machine_learning
- Regression Analysis: https://en.wikipedia.org/wiki/Regression_analysis
- Sales Forecasting: https://en.wikipedia.org/wiki/Forecasting
