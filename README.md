# Student Academic Performance Analysis and Visualization System

A Python project that loads, validates, analyzes, and visualizes student exam records using object-oriented programming (OOP), descriptive statistics, hypothesis testing, and charts.

## Features

- **Data loading & validation:** Reads CSV files with Python's built-in `csv` and `os` modules, skips invalid rows without crashing, and preserves valid `0` scores.
- **Flexible grading rules:** Supports A–F (`StandardAFPolicy`) and Pass/Fail (`PassFailPolicy`) grading scales.
- **Statistical analysis:** Computes descriptive statistics (`NumPy`) and runs an independent two-sample t-test comparing test-prep groups (`SciPy`).
- **Visualizations:** Generates histograms, box plots, scatter plots with trend lines, and grade distribution charts (`Matplotlib`).

## Repository Structure

```text
python_group_project/
├── README.md                    # Project documentation and setup guide
├── StudentsPerformance.csv      # Source dataset (1,000 student records)
└── python_group_project.ipynb   # Main notebook (Parts 1, 2, and 3)
```

## Requirements

- **Python 3**
- **Packages:** `numpy`, `scipy`, `matplotlib`, `jupyter` *(the OOP data loader itself only uses Python's built-in `csv` and `os` modules)*

## Quick Start

1. **Clone or download the repository**
   ```bash
   git clone [https://github.com/aidenlee213/python_group_project.git](https://github.com/aidenlee213/python_group_project.git)
   cd python_group_project
   ```
   *(Or click **Code → Download ZIP** on GitHub and extract it.)*

2. **Install dependencies**
   ```bash
   pip install numpy scipy matplotlib jupyter
   ```

3. **Keep the files together**  
   Make sure `StudentsPerformance.csv` and `python_group_project.ipynb` stay in the same folder.

4. **Launch and run the notebook**
   ```bash
   jupyter notebook python_group_project.ipynb
   ```
   Then run all cells in order (**Kernel → Restart & Run All**).

## Expected Output

Running the notebook with the included dataset should produce:

- `1,000` valid records loaded, `0` skipped
- Grade counts: `A: 52`, `B: 146`, `C: 261`, `D: 256`, `F: 285`
- Test-prep groups: `358` completed / `642` none
- Statistical test outputs and plots displayed inline

## Using Your Own Data

To run the notebook on a different CSV file, replace `StudentsPerformance.csv` in the same folder (or update the file path passed to `load_from_csv()`). Your CSV must include these column headers:

- `gender`
- `test preparation course`
- `math score` (numeric, `0`–`100`)
- `reading score` (numeric, `0`–`100`)
- `writing score` (numeric, `0`–`100`)

## Dataset

The included `StudentsPerformance.csv` dataset (1,000 rows, 8 columns) is sourced from [Students Performance in Exams on Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams).
