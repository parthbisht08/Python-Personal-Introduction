# Python Personal Introduction

A beginner-friendly Python command-line application that collects a user's basic details (name, age, and favourite hobby) and displays a formatted personalized welcome message.

## Features
- Interactive command-line prompts using Python's built-in `input()` function
- Clean, formatted terminal output using f-strings
- Zero external dependencies (uses only the Python Standard Library)

## Project Structure
```text
Python-Personal-Introduction/
├── personal_intro.py    # Main Python script
├── requirements.txt     # Project dependencies (none required)
├── screenshot.png       # Output screenshot from VS Code
├── .gitignore           # Git ignore rules
└── README.md            # Project documentation
```

## Prerequisites
- Python 3.6 or higher installed on your machine

## How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/parthbisht08/Python-Personal-Introduction.git](https://github.com/parthbisht08/Python-Personal-Introduction.git)
   cd Python-Personal-Introduction
   ```

2. **Run the script:**
   ```bash
   python personal_intro.py
   ```
   *(If `python` is not recognized, try `python3 personal_intro.py`.)*

## Sample Output
```text
===== PERSONAL INTRODUCTION =====
What is your name? Parth
How old are you? 21
What is your favourite hobby? Coding

===== WELCOME =====
Hello Parth! Welcome to Python.
You are 21 years old.
Your favourite hobby is Coding.
Thank you for introducing yourself!
```

## Screenshot
![Program Output Screenshot](screenshot.png)
