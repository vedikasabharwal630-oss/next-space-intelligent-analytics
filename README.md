# Next Space – Intelligent Space Analytics

An intelligent space monitoring and analytics system designed to analyze room occupancy and environmental conditions using machine learning, sensor data, and interactive dashboard visualizations.

## About the Project

Next Space is a smart space analytics solution that uses environmental sensor readings to understand occupancy patterns and monitor indoor conditions. It applies machine learning algorithms to analyze sensor data, detect anomalies, and generate meaningful insights to support smarter space utilization.

## Key Features

- **Occupancy Analysis:** Analyze room occupancy using environmental sensor readings.
- **Machine Learning Predictions:** Implement multiple classification algorithms for occupancy analysis.
- **Anomaly Detection:** Identify unusual patterns in sensor readings.
- **Environmental Analytics:** Analyze temperature, light, sound, and CO₂ levels.
- **Interactive Dashboard:** Visualize occupancy trends and environmental insights.
- **Manual Sensor Input:** Enter readings manually and obtain analytical outputs.
- **Recommendations:** Generate insights to support better workplace and space optimization.

## Technologies Used

**Programming Language:** Python

**Data Processing:** Pandas, NumPy

**Data Visualization:** Matplotlib, Seaborn, Plotly

**Machine Learning:** Scikit-learn

**Model Persistence:** Joblib

**Dashboard:** Gradio

**Development Environment:** Google Colab, Jupyter Notebook

## Machine Learning Algorithms

The project uses the following machine learning algorithms:

- Random Forest Classifier
- Decision Tree Classifier
- K-Nearest Neighbors (KNN)
- Logistic Regression

Additional anomaly detection functionality is included in the project.

## Project Structure

```text
next-space-intelligent-analytics/
│
├── Next_Space_Intelligent_Space_Analytics.ipynb
├── README.md
├── requirements.txt
│
├── models/
│   ├── anomaly_detection.pkl
│   ├── decision_tree.pkl
│   ├── knn.pkl
│   ├── logistic_regression.pkl
│   └── random_forest.pkl
│
├── data/
│   ├── Occupancy_Estimation.csv
│   └── processed_occupancy_data.csv
│
├── visualizations/
│   ├── anomaly_detection.png
│   ├── anomaly_summary.csv
│   ├── co2 analysis.png
│   ├── decision tree confusion matrix.png
│   ├── light_analysis.png
│   ├── model comparison.csv
│   ├── model_comparison.png
│   ├── occupancy_distribution.csv
│   ├── occupancy_distribution.png
│   ├── sound_analysis.png
│   └── temperature_analysis.png
│
└── dashboard/
    ├── dasboard_logo.png
    ├── dashboard_smart_office.png
    ├── dashboard workplace.png
    ├── next_space_fixed.png
    ├── project_summary.json
    ├── recommendations.json
    ├── smart_office_map.png
    └── workplace_optimization_fixed.png
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/vedikasabharwal630-oss/next-space-intelligent-analytics.git
cd next-space-intelligent-analytics
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Project

Open the `Next_Space_Intelligent_Space_Analytics.ipynb` notebook in Google Colab or Jupyter Notebook.

Ensure that the required datasets and trained model files are available in their respective folders before executing the notebook.

**Note:** The notebook was developed in Google Colab. Some paths and setup instructions may need adjustment when running it locally.

## Project Status

**Completed:** Core data analysis, machine learning model development, visualization generation, and dashboard implementation.

The project repository contains the notebook, datasets, trained models, visualizations, and dashboard resources.

## Developers

- **Vedika Sabharwal**
- **Swati Shah**

---

*Next Space – Intelligent Space Analytics | Smarter Spaces Through Data and AI* as an Intelligent Space Analytics project.


