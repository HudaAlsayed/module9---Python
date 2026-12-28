# Module 9 — Python Dictionaries

## Overview

This module introduces Python dictionaries and their associated methods and functions. It focuses on accessing dictionary data, filtering values, calculating averages, and sorting nested dictionaries.

## Project Structure

```text
module9/
├── ex00/
│   └── your_namebook.py
├── ex01/
│   └── family_affairs.py
├── ex02/
│   └── help_your_professor.py
├── ex03/
│   └── persons_of_interest.py
└── README.md
```

## Exercises

### EX00 — Your Namebook

**File:** `your_namebook.py`

- Create a function called `array_of_names`.
- Accept a dictionary containing first names and last names.
- Capitalize the first letter of each name.
- Return a list containing the full names.

**Concepts:** Dictionaries, `.items()`, `.capitalize()`, loops, `.append()`, and `return`.

### EX01 — Family Affairs

**File:** `family_affairs.py`

- Create a function called `find_the_redheads`.
- Accept a dictionary containing people's names and hair colors.
- Use `filter()` to find people with red hair.
- Convert the result into a list before returning it.

**Concepts:** Dictionaries, `.keys()`, `filter()`, `lambda`, and `list()`.

### EX02 — Help Your Professor

**File:** `help_your_professor.py`

- Create a function called `average`.
- Accept a dictionary containing student names and scores.
- Calculate and return the average score.

**Concepts:** Dictionaries, `.values()`, `sum()`, `len()`, and arithmetic operations.

### EX03 — Persons of Interest

**File:** `persons_of_interest.py`

- Create a function called `famous_births`.
- Accept a dictionary containing information about famous scientists.
- Sort people by their birth dates.
- Display each person's name and birth year in the required format.

**Concepts:** Nested dictionaries, `.items()`, `sorted()`, `lambda`, and loops.

## How to Run

Navigate to the relevant exercise directory:

```bash
cd ~/discovery_piscine/module9/ex00
```

Make the Python file executable:

```bash
chmod +x your_namebook.py
```

Run it:

```bash
./your_namebook.py
```

Repeat the process for the other exercises, changing the directory and filename.

## Key Learning Outcomes

After completing this module, I learned how to:

- Create and work with Python dictionaries.
- Access dictionary keys and values.
- Iterate through dictionary entries.
- Filter dictionary data using `filter()`.
- Use lambda functions.
- Calculate averages using `sum()` and `len()`.
- Sort dictionary entries using `sorted()`.
- Work with nested dictionaries.
- Create and execute Python scripts from the terminal.

## Technologies

- Python 3
- Visual Studio Code
- Linux Terminal
- Git and GitHub
