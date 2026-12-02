# Student Record and Academic Management System (Unit 3)

A modular Python console project that manages student information, marks, attendance, and report cards with persistent JSON storage.

## Features
- Add, search, update, and delete student records
- Store records permanently in `data/students.json`
- Calculate average marks and grades
- Store attendance percentages
- List student records
- Generate report cards in text format
- Handle invalid inputs and file errors

## Project Structure
```text
Unit3_Student_Record_Management_System/
├── src/
│   ├── main.py
│   └── student_manager.py
├── data/
│   └── students.json
├── reports/
├── docs/
├── screenshots/
├── README.md
└── .gitignore
```

## Requirements
- Python 3.8 or newer
- No external libraries required

## Run
1. Download or clone this repository.
2. Open the project folder in terminal.
3. Run:
   ```bash
   python src/main.py
   ```
   On some systems use `python3 src/main.py`.

## Grade Scale
| Average | Grade |
|---|---|
| 90–100 | A |
| 80–89.99 | B |
| 70–79.99 | C |
| 60–69.99 | D |
| 40–59.99 | E |
| Below 40 | F |

## Concepts Demonstrated
Functions, modular programming, JSON file handling, built-in functions, loops, conditional statements, exception handling, sorting, and basic testing.

## Author
Student Python Unit 3 Project
