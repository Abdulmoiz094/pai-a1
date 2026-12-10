# Student Marks Analysis — PAI Assignment 01

Programming for Artificial Intelligence | Fall 2026 | DHA Suffa University

Student 1 name / ID: **Abdul Moiz (CSD-241044)**  
Student 2 name / ID: **Owais Soomro (CSD-241022)**  
GitHub repository: https://github.com/Abdulmoiz094/pai-a1

## Part (a): Environment setup (Windows Command Prompt)

These are the commands to run on your own computer. If you extracted the supplied `pai-a1` folder, open a terminal inside it and skip `mkdir` and `cd`.

```bat
python -m pip install uv
mkdir pai-a1
cd pai-a1
uv venv --python 3.13
.venv\Scripts\activate.bat
```

A virtual environment keeps the libraries of one project separate from other Python projects.
It also helps avoid version conflicts when different projects require different packages.

## Part (b): Install and verify

```bat
uv pip install numpy pandas matplotlib ipykernel
uv pip freeze > requirements.txt
python check_env.py
```

The included requirements record the core packages and dependencies from the test runtime. The freeze command records the actual packages installed in your own environment. The additional `ipykernel` package allows the notebook to run in VS Code.

## Parts (c)–(h): Run the notebook

Open `analysis.ipynb` in VS Code, select the `.venv` Python kernel, click Run All and save. Keep `students.csv` in the project folder. The included notebook has tested outputs, but the local version and environment prefix should be regenerated on your computer.

The notebook loads the 40-student dataset, inspects and slices the array, calculates statistics and weighted totals with NumPy, and compares the two groups of 20 students.

## Part (i): GitHub

Create an empty repository named `pai-a1` on GitHub. Fill both group members' details and your actual repository URL in the notebook and README. Then run the following commands in the project folder (replace `<username>` with your GitHub username).

```bat
git init
git add .
git commit -m "Assignment 1"
git branch -M main
git remote add origin https://github.com/<username>/pai-a1.git
git push -u origin main
```

The `.gitignore` file excludes the virtual environment. Share the working repository link and both students' IDs with the teacher; grant access if private.

## Viva review

- `skiprows=1` skips the CSV header; `dtype=int` loads integer marks.
- `data[9]` selects the tenth row because indexing starts at zero.
- `axis=0` calculates a result for each assessment column.
- `np.dot` multiplies marks by their weights and adds the products for each student.
- `np.argmax` returns a position; the ID is read from column zero at that position.
- `reshape(-1, 1)` changes totals from a 1D array to a column; `hstack` joins columns; `vsplit` divides rows into two halves.

Review every line and run the commands yourself before submitting.
