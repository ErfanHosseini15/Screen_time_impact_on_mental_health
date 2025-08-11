Here’s a refined, data-scientist–style `README.md` draft for your repository, based on the **Digital Habits vs. Mental Health dataset** as documented on Kaggle. Let me know if you'd like me to tweak any part to better reflect your project-specific analysis or findings!

---

## Screen Time Impact on Mental Health

### Overview

This project investigates the relationship between **digital habits of Generation Z**—specifically screen time and social media usage—and **mental health outcomes**. By analyzing self-reported patterns (e.g., daily online engagement, emotional well-being), the aim is to understand how digital behavior correlates with factors like stress, mood, and sleep. ([Kaggle][1], [Select Dataset][2])

---

### Dataset Description

The dataset was originally sourced from Kaggle under the title *"Digital habits of Gen Z and their influence on stress and mood levels."* ([Kaggle][1]) While the full schema isn't publicly displayed, it's typical of this dataset to include variables such as:

* **Demographics**: age, gender, education/employment status
* **Digital habits**: average screen time, social media platforms used
* **Psychological indicators**: levels of distraction, restlessness, worry, mood fluctuations, sleep issues

---

### Project Structure

```
.
├── dataset/
│   └── digital_habits_vs_mental_health.csv
└── code.ipynb
```

* `dataset/`: contains the survey data in CSV format.
* `code.ipynb`: a Jupyter notebook where exploration, visualization, and modeling take place.

---

### Analysis Workflow (in code.ipynb)

1. **Data Ingestion & EDA**

   * Load the CSV and inspect columns, types, and basic statistics.
   * Visualize relationships (e.g., screen time vs. mood).
2. **Data Cleaning & Preprocessing**

   * Handle missing values or outliers.
   * Encode categorical variables (e.g., platforms used).
3. **Feature Engineering**

   * Derive insights like aggregated screen-time, platform counts, or normalized daily habits.
4. **Modeling**

   * Optionally build predictive models (e.g., logistic regression, random forest) to classify or regress mental health indicators.
5. **Evaluation & Interpretation**

   * Evaluate using metrics like accuracy, precision, or regression loss.
   * Interpret results with feature importance and visual plots.
6. **Key Findings**

   * Summarize notable patterns (e.g., high screen time correlates with increased restlessness or sleep disruption).

---

### Dependencies

Below are typical tools you might be using in your notebook:

```text
- Python (>=3.8)
- pandas
- numpy
- matplotlib / seaborn
- scikit-learn
- (optional) xgboost, plotly
```

---

### How to Run

1. Clone the repo:

   ```bash
   git clone https://github.com/ErfanHosseini15/Screen_time_impact_on_mental_health.git
   cd Screen_time_impact_on_mental_health
   ```
2. Install dependencies:

   ```bash
   pip install pandas numpy scikit-learn seaborn matplotlib
   ```
3. Launch the notebook:

   ```bash
   jupyter notebook code.ipynb
   ```

---

### Summary

This project aims to shed light on how screen time and social media usage influence mental well-being among Gen Z. Through a combination of EDA, statistical modeling, and visual storytelling, it offers insights into behavioral trends impacting mental health—and potentially guides healthier digital habits.

---

### (Optional) Future Extensions

* **Expand modeling**: incorporate machine learning pipelines, hyperparameter tuning, and cross-validation.
* **Time series analysis**: if multi-day data is available, analyze trends over time.
* **Interactive dashboard**: visualize patterns interactively using frameworks like Plotly Dash or Streamlit.

---

Let me know your notebook’s core findings or any special visualizations, and I can weave those into this `README` for added polish!

[1]: https://www.kaggle.com/datasets/abhishekdave9/digital-habits-vs-mental-health-dataset?utm_source=chatgpt.com "Screen Time Impact on Mental Health | Kaggle"
[2]: https://www.selectdataset.com/dataset/2a2ec86adc5e10b5600b17a5d635e961?utm_source=chatgpt.com "Screen Time Impact on Mental Health - selectdataset.com"
