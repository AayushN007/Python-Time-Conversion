# Python Time Conversion

## Overview

This program converts a time from 12-hour AM/PM format to
24-hour format.

## Example

Input:

07:05:45PM

Output:

19:05:45

## How It Works

The program checks whether the given time is AM or PM.

- `12 AM` is converted to `00`
- `12 PM` remains `12`
- Other PM hours have `12` added to them
- Other AM hours remain unchanged

## Concepts Covered

- Strings
- String slicing
- Conditional statements
- Type conversion
- Functions
- 12-hour to 24-hour time conversion

## Complexity

### Time Complexity

O(1)

### Space Complexity

O(1)

## Repository Structure

```text
Python-Time-Conversion/
│
├── TimeConversion.py
└── README.md
