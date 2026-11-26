# Student Academic Performance Analytics

A professional AI/ML project that predicts student academic outcomes using machine learning. The system analyzes student demographics, engagement patterns, and assessment scores to predict whether students will pass, fail, withdraw, or achieve distinction.

## Project Overview

This project implements a complete machine learning pipeline for predicting student academic performance:

- **Data Loading**: Load student data from CSV files
- **Preprocessing**: Clean and transform raw data
- **Feature Engineering**: Create meaningful features for the model
- **Model Training**: Train ensemble ML models
- **Predictions**: Predict student outcomes
- **Recommendations**: Generate personalized recommendations for at-risk students
- **Dashboard**: Interactive Streamlit dashboard

## Dataset

The project uses the UCI Open University Learning Analytics Dataset with the following CSV files:

| File | Description | Used For |
|------|------------|---------|
| `students.csv` | Student demographics and final results | Target variable, demographics |
| `student_assessments.csv` | Student assessment scores | Feature engineering |
| `assessments.csv` | Assessment metadata | Feature context |
| `courses.csv` | Course information | Feature engineering |

**Target Variable**: `final_result` (Pass/Fail/Withdrawn/Distinction)

## Virtual Environment Setup

### Step 1: Create Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on Linux/Mac
source venv/bin/activate
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure Database (Optional)

Set environment variables for PostgreSQL connection:

```bash
# On Windows
set DB_HOST=localhost
set DB_PORT=5432
set DB_NAME=student_analytics
set DB_USER=postgres
set DB_PASSWORD=your_password

# On Linux/Mac (export)
export DB_HOST=localhost
export DB_PORT=5432
export DB_NAME=student_analytics
export DB_USER=postgres
export DB_PASSWORD=your_password
```

Alternatively, create a `.env` file in the project root:

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=student_analytics
DB_USER=postgres
DB_PASSWORD=your_password
```

## Usage

### Running the Full Pipeline

```bash
python main.py
```

This will:
1. Run Exploratory Data Analysis
2. Train the ML model
3. Make sample predictions

### Individual Commands

```bash
# Run only EDA
python main.py --eda

# Train the model
python main.py --train

# Make predictions
python main.py --predict
```

### Running the Dashboard

```bash
streamlit run app/app.py
```

The dashboard will open at `http://localhost:8501`

## Project Structure

```
student-performance-analytics/
├── data/                    # Dataset files
│   ├── students.csv          # Main student data (target + features)
│   ├── student_assessments.csv  # Assessment scores
│   ├── assessments.csv      # Assessment metadata
│   └── courses.csv        # Course information
│
├── src/                    # Source code
│   ├── data_preprocessing.py  # Data loading & cleaning
│   ├── feature_engineering.py  # Feature creation
│   ├── model_training.py  # ML model training
│   ├── prediction.py   # Make predictions
│   ├── recommendation.py # Generate recommendations
│   └── eda_analysis.py  # Exploratory analysis
│
├── models/                # Trained models
│   └── trained_model.pkl
│
├─��� app/                  # Dashboard
│   └── app.py           # Streamlit dashboard
│
├── database/             # Database config
│   └── db_config.py    # PostgreSQL configuration
│
├── reports/            # Generated reports
│   └── insights.md   # EDA insights
│
├── notebooks/         # Jupyter notebooks
│   └── eda.ipynb
│
├── requirements.txt    # Dependencies
└── main.py          # Entry point
```

## Model Performance

The model predicts student outcomes with the following classes:

| Class | Encoding | Description |
|-------|---------|------------|
| Fail | 0 | Failed the course |
| Withdrawn | 1 | Withdrew from the course |
| Pass | 2 | Passed the course |
| Distinction | 3 | Passed with distinction |

Expected metrics (approximate):
- Accuracy: ~75-85%
- Precision: ~75-85%
- Recall: ~75-85%
- F1-Score: ~75-85%

## Features Used

The model uses features from:

1. **Demographics**: Gender, age, region, education level
2. **Academic History**: Previous attempts, study credits
3. **Assessment Performance**: Average score, max/min score, score consistency
4. **Engagement**: Number of assessments, submission patterns

## Dependencies

- Python 3.8+
- pandas>=2.0.0
- numpy>=1.24.0
- scikit-learn>=1.3.0
- streamlit>=1.28.0
- psycopg2-binary>=2.9.0
- sqlalchemy>=2.0.0
- matplotlib>=3.7.0
- seaborn>=0.12.0

## License

This project is for educational purposes.

## Author

Created for student academic performance prediction project.
