# College Major Salary Outcomes

**Individual data science project · Rian Touri · Michigan State University (CMSE 201, Spring 2026)**

An exploratory analysis of how starting and mid-career salaries differ across **50 college majors** and **320 schools in five U.S. regions**, using historical Wall Street Journal / PayScale salary data.

[View the analysis notebook](salary_analysis.ipynb) · [Original dataset](https://www.kaggle.com/datasets/wsj/college-salaries)

## Results at a glance

| Finding | Result |
| --- | --- |
| Highest mid-career median among majors | Chemical Engineering — $107,000 |
| Highest percentage growth | Mathematics and Philosophy — about 103.5% each |
| Highest unweighted regional mean of school mid-career medians | California — $93,132 |

![Horizontal bar chart showing the ten majors with the highest historical mid-career median salary](mid-career-salaries.png)

## Approach

- Cleaned and converted currency-formatted salary fields to numeric data with **pandas**.
- Calculated absolute and percentage changes from starting to mid-career median salary.
- Compared majors through a ranked bar chart, scatter plot, dumbbell chart, normalized heatmap, and growth chart.
- Aggregated school-level medians by geographic region and visualized the five regional comparisons.

**Tools:** Python, pandas, NumPy, Matplotlib, Jupyter Notebook.

## Reproduce the analysis

1. Download the data from [Where it Pays to Attend College](https://www.kaggle.com/datasets/wsj/college-salaries).
2. Place `degrees-that-pay-back.csv` and `salaries-by-region.csv` in a local `data/` folder inside this repository. The raw third-party datasets are not redistributed here.
3. Install the Python dependencies and launch the notebook from the repository root:

```bash
python -m pip install -r requirements.txt
jupyter notebook salary_analysis.ipynb
```

The notebook includes six saved visualization outputs and was tested against the original project data.

## Limitations

This is exploratory work based on a historical survey, not a forecast of present-day pay. The reported salaries are aggregate medians rather than individual career trajectories. Regional averages are unweighted school-level comparisons; no adjustment is made for cost of living, employment sector, or graduate education. Observed differences do not establish causation.

## Credits

Original CMSE 201 project by **Rian Touri**. Data: Wall Street Journal / PayScale, distributed via Kaggle. This portfolio edition preserves the original analyses with AI-assisted documentation, portable paths and visualization cleanup.
