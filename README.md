# Student Study Habits & AI Impact on Grades: Exploratory Data Analysis

An end-to-end exploratory data analysis (EDA) in Python of how students' study habits and use of AI tools relate to their final exam scores. The notebook covers data-quality checks, cleaning, outlier handling, skewness treatment, and five analytical questions, each answered with a chart and written observations.

> **Key result:** students who use AI to _understand concepts_ score highest (72.8 on average), while _study hours per day_ is by far the strongest factor linked to the exam score (r ≈ 0.81). The results are associations, not proof of cause and effect.

## Contents

- [Dataset](#dataset)
- [Questions answered](#questions-answered)
- [Workflow](#workflow)
- [Key findings](#key-findings)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)
- [Limitations](#limitations)
- [Acknowledgements and license](#acknowledgements-and-license)

## Dataset

**Student Study Habits and AI Impact on Grades** from Kaggle (`engammaratef/student-study-habits-and-ai-impact-on-grades`): 5,000 students, 8 columns.

| Column                  | Description                                                                  |
| ----------------------- | ---------------------------------------------------------------------------- |
| `Student_ID`            | Unique student identifier                                                    |
| `Study_Hours_Per_Day`   | Hours of study per day                                                       |
| `Attendance_Percentage` | Class attendance (%)                                                         |
| `AI_Tools_Usage_Hours`  | Hours per day spent using AI tools                                           |
| `AI_Usage_Purpose`      | Concept Understanding, Summarization, Direct Assignment Solving, or Not Used |
| `Sleep_Hours_Per_Night` | Hours of sleep per night                                                     |
| `Previous_GPA`          | Previous GPA (4.0 scale)                                                     |
| `Final_Exam_Score`      | Final exam score (target, out of 100)                                        |

## Questions answered

1. Do students who use AI tools perform better than those who do not?
2. Which AI usage purpose is most common?
3. Which AI usage purpose is associated with the highest exam scores?
4. How strongly is attendance associated with final exam performance?
5. Are students with lower GPAs more dependent on AI tools?

## Workflow

Every step in the notebook states its sources, records observations, and gives a reason for each decision.

| Step | What was done                                                                                                    |
| ---- | ---------------------------------------------------------------------------------------------------------------- |
| 1–4  | Define questions, load the data, inspect structure and summary statistics                                        |
| 5    | **Data quality:** missing values, duplicates, impossible values, inconsistent codes                              |
| 6    | **Cleaning:** logical and median filling, removal of contradictory rows, duplicate check                         |
| 7    | **Outliers:** IQR rule, boxplots, test of what capping would change, keep/cap/remove decision per column         |
| 8    | **Skewness:** skew table and histograms; log (`log1p`) vs square-root comparison for skewed columns              |
| 9    | **Five analytical questions** using `groupby`, `merge` and aggregation, each with a chart and a statistical test |
| 10   | **Conclusion:** summary of findings, recommendations, limitations                                                |

**Main cleaning decisions**

- 375 missing values (75 in each of five columns) were filled, not dropped. Rows with the "Not Used" label and missing AI hours were set to 0, because "Not Used" logically means zero hours. The other gaps used the median.
- 1 row was removed (a "Summarization" student with 0 AI hours), leaving 4,999 of 5,000 rows.
- All outliers were kept: they are plausible values inside valid ranges, and capping barely changed the means.
- Only `AI_Tools_Usage_Hours` was skewed (1.17). A square-root transform (skew ≈ −0.08) beat log (≈ 0.16) and is stored as `AI_Hours_sqrt`.

## Key findings

| Question | Finding                                                                                                                                                              |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Q1       | AI users score about 3.8 points higher on average (70.4 vs 66.6; Welch t-test p ≈ 1e-22).                                                                            |
| Q2       | Concept Understanding is the most common purpose (39.0% of students). 78.7% of students use AI in some way.                                                          |
| Q3       | Concept Understanding scores highest (72.8). Direct Assignment Solving scores lowest (65.7), but its gap from non-users is not statistically significant (p ≈ 0.09). |
| Q4       | Scores rise about 10 points from under 60% attendance (62.8) to 90%+ (73.1), a moderate link (r ≈ 0.23).                                                             |
| Q5       | No. AI use does not differ meaningfully by GPA band (chi-square p ≈ 0.12; r ≈ 0.00 between GPA and AI hours).                                                        |

**Recommendations from the analysis:** encourage AI for understanding rather than for answers, redesign assessments instead of banning AI, give early support to students below 70% attendance, invest in study-skills programmes, and apply one AI policy to all students.

## Getting started

**Requirements:** Python 3.9+ and the packages below.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Student_Study_Habits_AI_Impact_completed.ipynb
```

**Data:** the first code cell tries to download the dataset with `kagglehub`. If that is not available, download the CSV from the [Kaggle dataset page](https://www.kaggle.com/datasets/engammaratef/student-study-habits-and-ai-impact-on-grades) and place it **in the same folder as the notebook**. The notebook will use it automatically.

**`requirements.txt`**

```
pandas
numpy
matplotlib
seaborn
scipy
jupyter
kagglehub
```

## Repository structure

```
.
├── Student_Study_Habits_AI_Impact_completed.ipynb   # the full analysis (Steps 1-10, outputs included)
├── requirements.txt
├── README.md
└── .gitignore                                        # keeps data files and virtual environments out of Git
```

The notebook is saved with its outputs, so the charts and tables render directly on GitHub without running anything.

## Limitations

- The data is **observational**. All results are associations, not proof of cause and effect (for example, motivated students may both use AI better and score higher).
- The values look generated within fixed bounds (attendance from 40, sleep 4 to 10 hours, GPA 2 to 4), and hours are probably self-reported. Treat the numbers as illustrative, not as a statement about real students.
- Median filling of 1.5% of values per column slightly reduces variation, though the effect is tiny.
- Only one exam score per student is available, so no change over time can be studied.

## Acknowledgements and license

- Dataset: [Student Study Habits and AI Impact on Grades](https://www.kaggle.com/datasets/engammaratef/student-study-habits-and-ai-impact-on-grades) on Kaggle. Please check its license and cite its author if you reuse the data.
- Outlier method: IQR rule from J. W. Tukey, _Exploratory Data Analysis_ (1977).
- Libraries: pandas, NumPy, SciPy, matplotlib, seaborn.
- Code and written analysis: released under the **MIT License** (add a `LICENSE` file), unless you choose otherwise.

## Author

**Ajikobi**: [GitHub](https://github.com/Larryking007) · [LinkedIn](www.linkedin.com/in/olanrewajumusa

)
