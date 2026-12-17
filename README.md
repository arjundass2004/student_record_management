# Student Record Management System

## Overview
The Student Record Management System is a menu-driven application developed using the C programming language. It helps users efficiently manage student records through file handling and structured programming.

## Features
- **Add Records:** Add new student details.
- **Delete Records:** Remove existing student records.
- **View Records:** Display all student information.
- **Modify Records:** Update student details.
- **Sort Records:** Organize student records.
- **Save Records:** Store student information using file handling.
- **Exit:** Save and exit the application.

## Technologies Used
- Programming Language: C
- Compiler: GCC
- IDE: Visual Studio Code
- Version Control: Git
- Repository Hosting: GitHub

## Project Structure
```text
Student_Record_Management/
│
├── main.c
├── stud.h
├── stud_add.c
├── stud_del.c
├── stud_mod.c
├── stud_save.c
├── stud_show.c
├── stud_sort.c
├── Makefile
├── build.sh
└── .gitignore
```

## Requirements
- Windows / Linux
- GCC Compiler
- Visual Studio Code (optional)

## How to Compile and Run

### Using GCC
```bash
gcc main.c stud_add.c stud_del.c stud_mod.c stud_save.c stud_show.c stud_sort.c -o student
```

### Run on Windows
```bash
.\student.exe
```

### Run on Linux
```bash
./student
```

## Application Menu
```text
========== STUDENT RECORD MENU ==========

A/a : Add New Record
D/d : Delete a Record
S/s : Show the List
M/m : Modify a Record
V/v : Save
T/t : Sort the List
E/e : Exit
```

## Learning Outcomes
- Understanding C programming concepts.
- Implementing structures and functions.
- File handling operations.
- Modular programming.
- Using Git and GitHub for version control.

## Author
Arjun R

## License
This project is available for educational and learning purposes.
