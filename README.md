# Python Learning Repository

A structured collection of Python study material: topic-by-topic Jupyter notebooks, hands-on assignments, and short Python Tutor code-tracing exercises. It was built while learning the language from the ground up, so the notebooks and assignments are meant to be read in order and run interactively.

<<<<<<< HEAD
---
=======
## About This Repository
>>>>>>> 054d0008d71a4c65a70d29c914fe2a2101de76f7

## 📌 What's Inside

| Folder | Contents |
| --- | --- |
| `jupyter-notebook/` | 19 lesson notebooks from "Getting Started" through classes, file handling, logging, plotting and linked lists, plus supporting `.py` modules and tests |
| `Assignments/` | 11 assignment folders (a01–a10 and e01) with student templates, instructor reference solutions, task descriptions and autograder tests |
| `pythontutor-problems/` | 24 small programs (`pythontutor-01.py` … `pythontutor-24.py`) for step-by-step code tracing on [Python Tutor](https://pythontutor.com/) |
| `res/` | Sample data files used by the file-handling notebooks and assignments |

---

## Repository Structure

```
Python/
├── Assignments/
│   ├── assignment1-autograder-test/          # a01.py, assignment-01.py, tests
│   ├── assignment2-defining-functions/       # a02.py, instructor/student versions
│   ├── assignment3-square-root-newton/       # Newton's method square root
│   ├── assignment4-nuces-grades/             # grade calculation with .md briefs
│   ├── assignment5-primes-and-factors/
│   ├── assignment6-primes-part-ii/
│   ├── assignment7-Nuces-grades-with-Lists/
│   ├── assignment8-lists-students/
│   ├── assignment9-dicts/
│   ├── assignment10-files/                   # line_count, character_count, move_lines
│   └── e01-diag-sum-spiral/                  # get_diag_sum(n)
│
├── jupyter-notebook/
│   ├── 01_getting_started.ipynb
│   ├── 02_library_functions_variables.ipynb
│   ├── 03_functions.ipynb
│   ├── 03_functions_part_II.ipynb
│   ├── 04_compound_statements.ipynb
│   ├── 04_compund_statements_part_II.ipynb
│   ├── 05_repetition.ipynb
│   ├── 06_sequences.ipynb
│   ├── 06_sequences_part_II.ipynb
│   ├── 07__dictionaries.ipynb
│   ├── 08_file_handling.ipynb
│   ├── 08_file_handling_part_II.ipynb
│   ├── 09_excetion_handling.ipynb
│   ├── 10_high_level_functions.ipynb
│   ├── 11_classes.ipynb
│   ├── 12_string_formatting.ipynb
│   ├── 13_plotting_intro.ipynb
│   ├── 14_list_mutability.ipynb
│   ├── 15__linked_lists.ipynb
│   ├── 16_logging.py                         # logging example (script, not notebook)
│   ├── basicmath.py                          # div() and bubble-sort helper
│   ├── debug_sqrt.py                         # debugging walkthrough
│   ├── test_basic.py / test_logging.py       # pytest-style tests
│   └── __pycache__/                          # generated, safe to delete
│
├── pythontutor-problems/
│   ├── pythontutor-01.py
│   ├── ...
│   └── pythontutor-24.py
│
└── res/
    ├── datafile.csv
    ├── datafile-out.csv
    ├── dummy.txt
    └── dummy-out.txt
```

<<<<<<< HEAD
> The `-out` files are the expected results of the read/write examples; they are useful for comparing your output.
=======
## Topics Covered
>>>>>>> 054d0008d71a4c65a70d29c914fe2a2101de76f7

---

## 📚 Notebook Topics

| # | Notebook | Topic |
| --- | --- | --- |
| 01 | `01_getting_started.ipynb` | Running Python, first expressions |
| 02 | `02_library_functions_variables.ipynb` | Variables, built-in/library functions |
| 03 | `03_functions.ipynb`, `03_functions_part_II.ipynb` | Defining and calling functions |
| 04 | `04_compound_statements.ipynb`, `04_compund_statements_part_II.ipynb` | `if`/`elif`/`else`, nested conditions |
| 05 | `05_repetition.ipynb` | `while` and `for` loops |
| 06 | `06_sequences.ipynb`, `06_sequences_part_II.ipynb` | Strings, lists, tuples, slicing |
| 07 | `07__dictionaries.ipynb` | Key–value data and dictionary operations |
| 08 | `08_file_handling.ipynb`, `08_file_handling_part_II.ipynb` | Reading/writing files with `res/` data |
| 09 | `09_excetion_handling.ipynb` | `try`/`except` and runtime errors |
| 10 | `10_high_level_functions.ipynb` | Functions as arguments, `map`/`filter`/`sorted` |
| 11 | `11_classes.ipynb` | Introduction to classes and objects |
| 12 | `12_string_formatting.ipynb` | `%`, `.format()`, f-strings |
| 13 | `13_plotting_intro.ipynb` | First plots (requires `matplotlib`) |
| 14 | `14_list_mutability.ipynb` | Aliasing, copying and mutable objects |
| 15 | `15__linked_lists.ipynb` | Building linked lists with objects |
| 16 | `16_logging.py` | Using the `logging` module (plain script) |

---

## Assignments

Each assignment folder generally follows the same layout:

- `aNN.py` — your working file with `#### YOUR CODE GOES HERE ####` markers
- `assignment-NN-student.py` / `.md` — the task template or written brief
- `assignment-NN-instructor.py` — reference solution
- `test_*.py` — optional autograder tests (assignment 1)

| # | Folder | Focus |
| --- | --- | --- |
| 01 | `assignment1-autograder-test` | Autograder workflow and basic function completion |
| 02 | `assignment2-defining-functions` | Writing and returning values from functions |
| 03 | `assignment3-square-root-newton` | Square root via Newton's method |
| 04 | `assignment4-nuces-grades` | Grade computation (with `.md` brief) |
| 05 | `assignment5-primes-and-factors` | Primality and factorisation |
| 06 | `assignment6-primes-part-ii` | Extended prime-number problems |
| 07 | `assignment7-Nuces-grades-with-Lists` | Grade reports using lists |
| 08 | `assignment8-lists-students` | Student records stored in lists |
| 09 | `assignment9-dicts` | Same data modelled with dictionaries |
| 10 | `assignment10-files` | `line_count`, `character_count`, `move_lines` over files |
| e01 | `e01-diag-sum-spiral` | `get_diag_sum(n)` — diagonal sum of a number spiral |

---

## Requirements

- **Python 3** (3.8+ recommended)
- **Jupyter Notebook / JupyterLab** for the `.ipynb` files
- **matplotlib** only for `13_plotting_intro.ipynb`
- **pytest** (optional) to run the test files in `jupyter-notebook/`
- Any editor — VS Code, JupyterLab, or a terminal

Install the optional extras:

```bash
python3 -m pip install notebook matplotlib pytest
```

---

## Getting Started

### 1. Open the notebooks

```bash
cd Documents/Python
jupyter notebook
```

Then open the `jupyter-notebook/` folder and start with `01_getting_started.ipynb`.

### 2. Run a script

```bash
python3 pythontutor-problems/pythontutor-01.py
```

<<<<<<< HEAD
### 3. Work on an assignment
=======
## How to Use This Repository
>>>>>>> 054d0008d71a4c65a70d29c914fe2a2101de76f7

```bash
cd Assignments/assignment3-square-root-newton
python3 a03.py
```

<<<<<<< HEAD
Fill in the code between the `#### YOUR CODE ... ####` markers, then run or test.
=======
## Learning Goals
>>>>>>> 054d0008d71a4c65a70d29c914fe2a2101de76f7

### 4. Run the tests

<<<<<<< HEAD
```bash
cd jupyter-notebook
pytest -q
```
=======
## Contributions
>>>>>>> 054d0008d71a4c65a70d29c914fe2a2101de76f7

### 5. (Optional) Virtual environment

<<<<<<< HEAD
```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install notebook matplotlib pytest
```
=======
## Note

Some assignment folders include instructor/reference files and automated tests. Use them responsibly for learning and follow the rules of your course or institution.
>>>>>>> 054d0008d71a4c65a70d29c914fe2a2101de76f7

---

## 💡 Suggested Study Order

1. Notebooks **01 → 16**, in numerical order.
2. After each notebook, re-type the examples instead of copying them.
3. Do the matching assignment without opening the instructor file.
4. Use `pythontutor-problems/` to practise tracing execution line by line.
5. Return to earlier assignments later and solve them again from scratch.

---

## ⚠️ Notes

- **Student vs instructor files:** `*-instructor.py` contains reference solutions. Try the student version first, then compare.
- **Intentional template bugs:** e.g. `a10.py` calls `line_count('.', eassy.txt)` with an undefined name — that is a placeholder to fix as part of the exercise.
- **Artifacts:** `__pycache__/` and `.ipynb_checkpoints/` are generated automatically and can be deleted.
- **Spelling in filenames:** `09_excetion_handling.ipynb` and `04_compund_statements_part_II.ipynb` keep their original names; rename them if you prefer, but update any references.
- **Plagiarism / course rules:** these are course assignments. Use the solutions to learn, and follow your institution's academic-integrity policy.

---

## 📄 License

No license is specified. This is personal study material — free to use for learning.
