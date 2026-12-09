# Employee & Project Data Analysis | Python Fundamentals

A Python fundamentals capstone project completed using **Python, Pandas and NumPy**. The project creates employee, project and seniority-level datasets, saves them as CSV files, and applies data cleaning, merging, conditional transformations, aggregation and filtering.

**Notebook:** [AnsMaria_Captsone_Python.ipynb](AnsMaria_Captsone_Python.ipynb)

## Project Brief

This project follows the *Capstone Project – Python Fundamentals* assignment provided by Skillovilla.

The brief defines three datasets:

- **Project:** project ID, project name, cost and status.
- **Employee:** employee ID, name, gender, city and age.
- **Seniority Level:** employee ID and designation level.

The assignment asks for three DataFrames to be created and saved as CSV files. Tasks 2–10 must use the saved CSV files. The designation scale in the brief is 1 (highest) through 4 (lowest); employees moving beyond level 4 are not eligible to head a project.

## Tools and Dependencies

- Python
- Pandas
- NumPy
- Jupyter Notebook

Install the required packages:

```bash
pip install pandas numpy notebook
```

The notebook imports only `pandas` and `numpy` as external Python libraries.

## Dataset Overview

The three source DataFrames are created directly in the notebook.

| Dataset | Rows | Columns | Columns |
|---|---:|---:|---|
| Project | 14 | 4 | ID, Project, Cost, Status |
| Employee | 5 | 5 | ID, Name, Gender, City, Age |
| Seniority Level | 5 | 2 | ID, Designation Level |

The Project dataset contains two missing Cost values. The notebook exports the source DataFrames to:

- `project_df.csv`
- `employee_df.csv`
- `seniority_df.csv`

It then reloads the CSV files with `pd.read_csv(..., index_col=0)` for the remaining tasks.

## Notebook Workflow

Run the notebook from top to bottom.

1. **Create DataFrames and CSV files** – Create the Project, Employee and Seniority Level DataFrames and save each as a CSV file.
2. **Handle missing project costs** – Use a `for` loop to identify missing Cost values and replace each with the mean of the available preceding Cost values.
3. **Split employee names** – Split `Name` into `First Name` and `Last Name`, then remove the original `Name` column.
4. **Merge the datasets** – Join the three loaded DataFrames using `ID` to create `Final`.
5. **Calculate project bonuses** – Add a `Bonus` column equal to 5% of project Cost for `Finished` projects; other statuses receive zero.
6. **Update designation levels** – Reduce the designation level by one for employees associated with `Failed` projects. The notebook groups by employee and retains the minimum updated designation level. It removes records at level 4 at this stage.
7. **Add name prefixes** – Add `Mr.` or `Mrs.` to `First Name` based on Gender and drop the Gender column.
8. **Apply age-based promotion** – Increase the updated designation level by one for employees older than 29. The notebook then creates `Final_without_4`, excluding records whose updated designation level is 4.
9. **Create employee project-cost summary** – Create `TotalProjCost` using a pivot table grouped by employee ID and prefixed first name.
10. **Filter employees by city** – Display employee details for records where the City contains the letter `o`.

## Output Examples

### Employee project-cost summary

The notebook's `TotalProjCost` pivot table produces the following values:

| Employee ID | First Name | Total Cost column |
|---|---|---:|
| A001 | Mr. John | 1,737,437.50 |
| A002 | Mrs. Alice | 1,340,000.00 |
| A003 | Mr. Tom | 1,362,500.00 |
| A004 | Mrs. Nina | 3,250,000.00 |
| A005 | Mrs. Amy | 1,883,500.00 |

**Calculation note:** The assignment brief describes Task 9 as adding the cost of all projects for each employee. In the notebook, `pd.pivot_table()` is called without an `aggfunc`, so Pandas uses its default mean aggregation. The displayed `Total Cost` values are therefore **average project costs per employee**, not summed project costs. The README retains the notebook's actual output and does not relabel it as a sum.

### Output sizes

| Output | Rows | Columns |
|---|---:|---:|
| Merged `Final` DataFrame | 14 | 11 |
| `Final_without_4` DataFrame | 11 | 11 |
| `TotalProjCost` pivot table | 5 | 1 |
| City filter (`City` contains `o`) | 4 | 11 |

## How to Run

1. Clone or download this repository.
2. Open a terminal in the repository directory.
3. Install the dependencies:

   ```bash
   pip install pandas numpy notebook
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `AnsMaria_Captsone_Python.ipynb`.
6. Run all cells in order, starting from Task 1.

**Note:** Task 1 creates the CSV files used by the later tasks. Run the notebook from its repository directory so the CSV files are saved and loaded from the expected location. If the kernel is restarted, rerun the notebook from the beginning.

## Assignment Reference and Attribution

The task requirements and source dataset definitions are based on the Skillovilla *Capstone Project – Python Fundamentals* brief supplied with this project. The source tables are defined within the notebook; the brief does not provide an external dataset URL.

## Skills Demonstrated

Python fundamentals | Pandas | NumPy | DataFrame creation | CSV import/export | Missing-value handling | `for` loops | String splitting | DataFrame merging | Conditional logic | Grouping | Pivot tables | Data filtering
