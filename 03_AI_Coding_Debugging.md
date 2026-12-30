
# 03. AI-Assisted Coding and Debugging

## 1. Introduction

AI-assisted coding means using Artificial Intelligence tools to generate, understand, improve, and debug programming code.

AI tools like ChatGPT help developers save time and improve productivity.

## 2. AI Code Generation

### Prompt

You are an expert Python developer.

Write a Python program to check whether a number is prime.

Requirements:
- Use a function.
- Explain the code.
- Keep the code beginner-friendly.

### Expected Python Code

def is_prime(n):
    if n <= 1:
        return False

    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False

    return True

number = 17

if is_prime(number):
    print("Prime Number")
else:
    print("Not a Prime Number")

## 3. AI-Assisted Debugging

Debugging means identifying and correcting errors in a program.

### Buggy Code

a = 10
b = 0
print(a / b)

### Prompt

You are a Python debugging expert.

Identify the error in the given code.
Explain why it occurs and provide corrected code.

### Identified Error

The program produces ZeroDivisionError because division by zero is not allowed in Python.

### Corrected Code

a = 10
b = 0

if b != 0:
    print(a / b)
else:
    print("Cannot divide by zero")

## 4. Code Optimization

AI can help improve code readability and performance.

### Prompt

Review the following Python code.
Improve its readability and efficiency.
Explain the changes.

## 5. Prompt Template for Coding

Role: You are an experienced software developer.

Task: [Describe the programming task]

Language: [Python / Java / JavaScript]

Requirements:
- Write clean code.
- Explain the logic.
- Handle edge cases.
- Include sample input and output.

## 6. Benefits of AI-Assisted Coding

- Faster code generation.
- Easier debugging.
- Better code readability.
- Learning new programming concepts.
- Improved developer productivity.

## Conclusion

AI-assisted coding helps developers generate code, identify bugs, and improve software quality. However, generated code must always be tested before use.
