■ Sudoku Grid Validator
■■■ Project by
**Name:** Tarun Pahadia
**Section:** H
**Branch:** Computer Science and Engineering (CSE)
■ Project Description
The Sudoku Grid Validator is a C programming project that checks whether a completed 9×9
Sudoku puzzle is a valid solution.
A Sudoku puzzle follows three simple rules:
1. Every row must contain the digits 1–9 exactly once.
2. Every column must contain the digits 1–9 exactly once.
3. Every 3×3 subgrid must contain the digits 1–9 exactly once.
If all three conditions are satisfied, the program displays “VALID SOLUTION”.
If any condition fails, it displays “INVALID SOLUTION”.
This project demonstrates your understanding of:
- 2D arrays (Matrix concept)
- Nested loops
- Functions and modular programming
- If–Else decision making
- Pointers and parameter passing
■ Concepts Used
C Programming Concepts
- 2D Arrays
- Nested Loops
- Functions
- If–Else Statements
- Pointers
Mathematical / Logical Concepts
- Logical data validation
- Matrix indexing
- Array-based frequency checking
■■ How to Compile
```bash
gcc sudoku_validator.c -o sudoku -lm
```
■■ How to Run
```bash
./sudoku
```
■ Example Terminal Output
Valid Sudoku
```
VALID SOLUTION
```
Invalid Sudoku
```
INVALID SOLUTION
```
■ Code Overview
| Function | Purpose |
|-----------|----------|
| check_rows() | Validates that each row contains digits 1–9 once |
| check_columns() | Validates that each column contains digits 1–9 once |
| check_subgrids() | Validates each 3×3 subgrid for digits 1–9 once |
| main() | Coordinates the checks and prints the final verdict |
■ Submission Details
Course: Clash of Coders — Capstone Project
Project: Sudoku Grid Validator
Student Name: Tarun Pahadia
Section: H
Branch: Computer Science and Engineering (CSE)
Submission Type: GitHub Repository
Submit via: https://forms.gle/bb15PhzYyiB4kRD4A
© 2025 — Tarun Pahadia (Section H, CSE Branch)