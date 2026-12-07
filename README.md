
# Week 6 Assignment: Python Error Handling

## Project Description

This project demonstrates how Python handles errors using try and except statements.

## Files

- **safe_tools.py:** Contains three functions for safe division, number conversion, and dictionary lookups using error handling.

- **README.md:** Provides information about the assignment and explains the use of error handling.

## Why can the if check not catch abc on its own?

An if statement can check conditions, but it cannot prevent an error that occurs when Python tries to convert invalid text into a number. For example, converting "abc" into an integer raises a ValueError. Using try and except allows the program to catch this error and continue running instead of crashing.
