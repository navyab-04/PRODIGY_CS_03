# PRODIGY_CS_03 – Password Complexity Checker

## Task Description

This task is part of the **Prodigy InfoTech Cyber Security Internship**.

The objective is to develop a Python program that evaluates the strength of a password based on multiple security criteria. The program checks the password length and verifies the presence of uppercase letters, lowercase letters, numbers, and special characters. It then provides feedback and suggestions to help users create stronger passwords.

---

## Features

- Check password strength
- Detect uppercase letters
- Detect lowercase letters
- Detect numbers
- Detect special characters
- Verify minimum password length
- Provide suggestions for improving weak passwords
- Menu-driven interface

---

## Technologies Used

- Python 3
- Regular Expressions (re Module)
- Visual Studio Code (VS Code)

---

## Task Structure

```
PRODIGY_CS_03/
│── password_checker.py
│── README.md
```

---

## How to Run the Project in Visual Studio Code

### Step 1

Open Visual Studio Code.

### Step 2

Open the project folder containing **password_checker.py**.

### Step 3

Open the integrated terminal:

```
Terminal → New Terminal
```

### Step 4

Run the program using:

```bash
python password_checker.py
```

### Step 5

Choose one of the following options:

- Check Password
- Exit

### Step 6

Enter a password to check its strength.

The program will display:

- Password Strength
- Suggestions (if required)

---

## Sample Output

```
===== PASSWORD COMPLEXITY CHECKER =====

1. Check Password
2. Exit

Enter your choice: 1

Enter Password: Navya

Password Strength: Very Weak

Suggestions:
- Password should be at least 8 characters long.
- Add at least one uppercase letter.
- Add at least one number.
- Add at least one special character.
```

```
===== PASSWORD COMPLEXITY CHECKER =====

1. Check Password
2. Exit

Enter your choice: 1

Enter Password: Navya@04

Password Strength: Very Strong
```

---

## Learning Outcomes

- Understanding password security principles
- Working with Python functions
- Using Regular Expressions (re module)
- Implementing conditional statements
- Building a menu-driven Python application
- Providing user-friendly feedback based on password strength

---

## Author

**Bagola Navya**

Cyber Security Intern – Prodigy InfoTech