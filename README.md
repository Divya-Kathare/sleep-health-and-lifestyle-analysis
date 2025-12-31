# 😴 Sleep Health and Lifestyle Analysis  
### Association Between Stress Level & Quality of Sleep

---

## 🧩 Problem Statement
Sleep quality is a critical indicator of overall health and productivity.  
One of the strongest suspected contributors to poor sleep is **psychological stress**.

This project investigates the relationship between **Stress Level** and **Quality of Sleep**
using historical lifestyle and health data, with the goal of determining whether stress
significantly affects sleep quality and identifying meaningful behavioral patterns.

---

## 📁 Dataset Overview
- **File:** `sleep_health_lifestyle_dataset.csv`
- **Records:** 374 individuals
- **Granularity:** One record per individual

### Key Columns Used
| Column | Description |
|------|------------|
| Stress Level | Subjective stress rating (scale: 1–10) |
| Quality of Sleep | Subjective sleep quality score (scale: 1–10) |
| Sleep Duration | Average daily sleep hours |
| Physical Activity Level | Daily physical activity (minutes) |
| Sleep Disorder | None, Insomnia, or Sleep Apnea |

---

## 🧠 Analytical Approach
The analysis follows a **statistics-driven, health-analytics workflow**:

1. **Data Preparation**
   - Loaded and validated categorical variables
   - Focused on Stress Level and Quality of Sleep

2. **Exploratory Distribution Analysis**
   - Cross-tabulation of stress levels vs sleep quality
   - Identification of dominant and extreme categories

3. **Probability Analysis**
   - Marginal probabilities
   - Joint probabilities
   - Conditional probabilities

4. **Statistical Independence Testing**
   - Chi-square test of independence
   - Hypothesis-based inference

---

## 📈 Key Insights
- **Lower stress levels** are strongly associated with **higher sleep quality**.
- **Higher stress levels (7–8)** consistently correspond to **poor sleep scores (4–6)**.
- Conditional probability analysis shows that good sleep is far more likely at lower stress levels.
- The chi-square test confirms a **statistically significant association** between stress and sleep quality.

---

## 🛠 Tools & Technologies
- **Python**
- **Pandas**
- **SciPy**
- **Jupyter Notebook**

---

## ▶️ How to Run the Project
1. Clone the repository
2. Open the notebook: Association_between_Categorical_Variables.ipynb
3. Run all cells sequentially to reproduce the full analysis

---

## 🎯 Analytical Outcome
This project demonstrates how **categorical probability analysis and hypothesis testing**
can be applied to real-world health data to uncover statistically meaningful relationships.
The results highlight stress as a key factor influencing sleep quality.

---

## 📌 Real-World Relevance
Applicable to:
- Health & wellness analytics
- Behavioral data analysis
- Lifestyle risk assessment
- Public health studies
- Data science interview case studies

---

## 🙋‍♀️ Author

**Divya Kathare**  
SQL • Data Analyst • Data Science Enthusiast  

🔗 GitHub: https://github.com/Divya-Kathare  
🔗 LinkedIn: https://www.linkedin.com/in/divya-kathare-41323a3a0  

⭐ If you find this project useful, consider starring the repository.

