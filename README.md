
# Machine Learning-Based Classification of Absorbing Aerosol Type & Their Radiative Impacts Over West Africa

This project implements a complete machine learning pipeline for aerosol classification and radiative forcing assessment using scikit-learn.

## Project Structure

```
aerosolbunawa/
├── 1_data_collection.py          # Step 1: Data loading and collection
├── 2_data_analysis.py            # Step 2: Exploratory Data Analysis (EDA)
├── 3_data_preprocessing.py       # Step 3: Data cleaning and preprocessing
├── 4_train_models.py             # Step 4: Machine Learning model training
├── 5_evaluate_models.py          # Step 5: Model evaluation and performance metrics
├── 6_radiative_forcing.py        # Step 6: Radiative forcing assessment
├── main_pipeline.py              # Complete pipeline orchestrator
├── requirements.txt              # Project dependencies
├── data/
│   ├── raw/                      # Raw aerosol data files
│   └── processed/                # Processed data
├── models/                       # Trained ML models
├── results/
│   ├── eda/                      # Exploratory analysis plots
│   ├── evaluation/               # Model evaluation results
│   └── radiative_forcing/        # Radiative forcing analysis
└── README.md                     # This file
```

## Installation

### Prerequisites
- Python 3.7 or higher
- pip or conda package manager

### Setup

1. **Clone or download the repository:**
```bash
cd aerosolbunawa
```

2. **Create a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

## Workflow Overview

### Step 1: Data Collection
**File:** `1_data_collection.py`

- Load aerosol data from CSV files
- Handle multiple data sources
- Display data statistics and information

**Usage:**
```python
from data_collection import DataCollector

collector = DataCollector(data_dir='data/raw')
data = collector.load_csv_data('aerosol_data.csv')
collector.get_data_info()
```

### Step 2: Data Analysis (EDA)
**File:** `2_data_analysis.py`

- Descriptive statistics
- Missing data analysis
- Feature distributions
- Correlation analysis
- Class distribution analysis

**Usage:**
```python
from data_analysis import DataAnalyzer

analyzer = DataAnalyzer(data)
analyzer.generate_eda_report('aerosol_type')
```

### Step 3: Data Preprocessing
**File:** `3_data_preprocessing.py`

- Handle missing values
- Remove duplicates
- Remove outliers
- Encode categorical features
- Scale numerical features
- Create train-test splits

**Usage:**
```python
from data_preprocessing import DataPreprocessor

preprocessor = DataPreprocessor(data)
preprocessor.handle_missing_values(method='mean')
preprocessor.remove_duplicates()
preprocessor.encode_categorical_features()
preprocessor.scale_features(method='standard')
X_train, X_test, y_train, y_test = preprocessor.get_train_test_split('aerosol_type')
```

### Step 4: Model Training
**File:** `4_train_models.py`

Trains 8 different ML models:
1. Random Forest
2. Gradient Boosting
3. Support Vector Machine (SVM)
4. Decision Tree
5. K-Nearest Neighbors (KNN)
6. Naive Bayes
7. Logistic Regression
8. Neural Network (MLP)

**Usage:**
```python
from train_models import ModelTrainer

trainer = ModelTrainer()
trainer.train_all_models(X_train, y_train)
trainer.save_all_models()
```

### Step 5: Model Evaluation
**File:** `5_evaluate_models.py`

- Calculate performance metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC)
- Generate confusion matrices
- Create comparison plots
- Generate classification reports

**Usage:**
```python
from evaluate_models import ModelEvaluator

evaluator = ModelEvaluator()
results_df = evaluator.evaluate_multiple_models(trainer.models, X_test, y_test)
evaluator.plot_model_comparison()
best_model = evaluator.get_best_model('F1-Score')
```

### Step 6: Radiative Forcing Assessment
**File:** `6_radiative_forcing.py`

- Calculate aerosol optical properties
- Compute Direct Radiative Forcing (DRF)
- Assess forcing by aerosol type
- Assess forcing by region
- Generate radiative forcing visualizations

**Usage:**
```python
from radiative_forcing import RadiativeForcingAssessor

forcing_assessor = RadiativeForcingAssessor()
forcing_assessor.generate_forcing_report(
    data,
    aerosol_type_column='aerosol_type',
    region_column='region',
    aod_column='aod',
    ssa_column='ssa',
    asy_column='asymmetry'
)
```

## Running the Complete Pipeline

The easiest way to run the entire workflow is using the main pipeline:

```bash
python main_pipeline.py
```

This will:
1. Load your data
2. Perform exploratory analysis
3. Preprocess the data
4. Train all models
5. Evaluate their performance
6. Assess radiative forcing impacts

**Before running, ensure:**
1. Your data file is in `data/raw/` directory
2. Update the configuration in `main_pipeline.py` with your column names
3. Your data has at least 50 samples

## Data Requirements

Your input CSV file should contain:

**Required columns:**
- Target column for classification (e.g., `aerosol_type`)
- Numerical features for model training

**For radiative forcing assessment:**
- `aod` - Aerosol Optical Depth
- `ssa` - Single Scattering Albedo
- `asymmetry` - Asymmetry factor
- `region` - Geographic region (optional)
- `aerosol_type` - Aerosol type classification

**Example data format:**
```
aod,ssa,asymmetry,aerosol_type,region,feature1,feature2,...
0.5,0.85,0.6,dust,Sahara,10.5,20.3,...
0.3,0.90,0.7,biomass_burning,Sahel,5.2,15.8,...
```

## Output Results

After running the pipeline, results are saved in:

### Data Processing
- `data/processed/` - Cleaned and scaled data

### Models
- `models/` - Trained model files (.pkl)

### Evaluation Results
- `results/evaluation/`:
  - `evaluation_results.csv` - Performance metrics
  - `confusion_matrix_*.png` - Confusion matrices
  - `model_comparison.png` - Model performance comparison
  - `feature_distributions.png` - Feature distributions
  - `correlation_matrix.png` - Feature correlations

### Radiative Forcing Results
- `results/radiative_forcing/`:
  - `radiative_forcing_by_type.png` - Forcing by aerosol type
  - `radiative_forcing_by_region.png` - Forcing by region
  - `aod_vs_forcing.png` - Relationship between AOD and forcing
  - `radiative_forcing_results.csv` - Numerical results

## Model Performance Metrics

The evaluation includes:
- **Accuracy**: Overall correctness of predictions
- **Precision**: Correctness of positive predictions
- **Recall**: Coverage of actual positive cases
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Area under the Receiver Operating Characteristic curve
- **Confusion Matrix**: Detailed prediction breakdown

## Radiative Forcing Calculations

The radiative forcing module calculates:
- **Top of Atmosphere (TOA) Forcing**: Net radiative forcing at the top
- **Surface Forcing**: Radiative forcing at the surface
- **Atmospheric Heating**: Difference between TOA and surface forcing
- **Optical Properties**: AOD, SSA, and asymmetry factors

## Customization

### Modify preprocessing parameters:
```python
preprocessor.handle_missing_values(method='median')  # or 'drop', 'forward_fill'
preprocessor.scale_features(method='minmax')  # or 'standard'
```

### Train specific models:
```python
trainer.train_random_forest(X_train, y_train, n_estimators=200)
trainer.train_neural_network(X_train, y_train, hidden_layer_sizes=(100, 50, 25))
```

### Adjust test size:
```python
X_train, X_test, y_train, y_test = preprocessor.get_train_test_split(
    'aerosol_type', 
    test_size=0.3  # 30% for testing
)
```

## Troubleshooting

### Issue: "File not found"
**Solution**: Ensure your CSV file is in the `data/raw/` directory

### Issue: "Column not found"
**Solution**: Verify column names match your actual data. Update the column names in the configuration.

### Issue: Memory error
**Solution**: Reduce dataset size or train models individually instead of all at once

### Issue: Model convergence warning
**Solution**: Increase `max_iter` parameter in neural network or gradient boosting models

## References

- Scikit-learn Documentation: https://scikit-learn.org/
- Aerosol Optical Properties: https://www.researchgate.net/topic/Aerosol-Optical-Depth
- Radiative Forcing: https://www.ipcc.ch/

## License

This project is for research purposes in atmospheric physics.

## Contributing

Contributions are welcome! Please fork the repository and submit pull requests.

## Contact

For questions or issues, please open an issue in the repository.

---

**Last Updated:** 2024
**Version:** 1.0
