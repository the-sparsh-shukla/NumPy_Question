# Python Basics & NumPy Practice

An interactive, beginner-friendly collection of Python and NumPy exercises. The
project is designed for learning by doing: each topic presents a question,
followed by executable Python code and, where applicable, the resulting output.

The notebooks can be opened in **Jupyter Notebook**, **JupyterLab**, or
**Google Colab**.

## What this project covers

### Python fundamentals

[`DSV_Assingnment.ipynb`](./DSV_Assingnment.ipynb) contains guided exercises
and scenario-based questions covering:

- Variables and Python's dynamic typing
- Common data types: integers, floats, strings, booleans, and lists
- Object identity (`is`) versus value equality (`==`)
- String operations and commonly used string methods
- `for` loops, `range()`, and `while` loops
- Conditional logic with `if`, `elif`, and `else`
- Arithmetic and the modulo (`%`) operator
- Defining functions, passing arguments, and returning values
- Local and global variable scope
- Small practical problems such as greetings, ticket pricing, attendance
  counters, and countdowns

### NumPy

[`NumPy_Lab_Practice_Questions_.ipynb`](./NumPy_Lab_Practice_Questions_.ipynb)
provides hands-on practice with:

- Array creation and array properties
- Array arithmetic and element-wise operations
- One-dimensional indexing and slicing
- Two-dimensional array indexing and slicing
- Reshaping arrays and transposing matrices
- Zeros, ones, identity matrices, ranges, and evenly spaced values

## Repository structure

```text
Python-Basics-DSV-01-main/
├── DSV_Assingnment.ipynb
├── NumPy_Lab_Practice_Questions_.ipynb
└── README.md
```

## Requirements

- Python 3.8 or newer
- Jupyter Notebook or JupyterLab
- NumPy

The Python fundamentals notebook uses only the Python standard library. NumPy
is required for the NumPy laboratory notebook.

## Getting started

### Option 1: Run locally with Jupyter

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Create and activate a virtual environment (recommended):

   **Windows PowerShell**

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS/Linux**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install the required tools:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install jupyter numpy
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open either notebook and run the cells from top to bottom. You can edit the
   examples, add your own solutions, and rerun cells to experiment.

### Option 2: Use Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook**.
3. Select either `.ipynb` file from this project.
4. Run each cell with **Shift + Enter**.

Colab already includes Python and NumPy, so no local installation is required.

## Suggested learning path

1. Start with `DSV_Assingnment.ipynb` to build a foundation in Python syntax,
   types, control flow, functions, and scope.
2. Try to answer each question before running the solution cell.
3. Change the example values and rerun the code to verify your understanding.
4. Continue with `NumPy_Lab_Practice_Questions_.ipynb` once you are comfortable
   with lists, loops, and indexing.
5. Extend the NumPy exercises with your own arrays and shapes.

## Working with the notebooks

- Run cells in order when opening a notebook for the first time.
- Restart the kernel and run all cells if a variable or output seems
  inconsistent.
- Treat the existing answers and outputs as reference material; attempt each
  exercise independently first.
- Notebook outputs may vary slightly by platform, especially displayed NumPy
  data types (for example, `int32` versus `int64`).

## Learning outcomes

After completing the exercises, you should be able to write small Python
programs using variables, built-in data types, conditions, loops, and
functions, and use NumPy arrays for basic numerical and matrix operations.

## License

No license file is currently included. If this project is intended for
redistribution or reuse, add a license that reflects the author's
requirements.
