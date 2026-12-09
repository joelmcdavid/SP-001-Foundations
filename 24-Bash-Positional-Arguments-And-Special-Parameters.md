# 📬 Positional Arguments & Special Parameters

## 🎯 Learning Objectives

- Pass information into scripts
- Validate input
- Understand special parameters

---

## Positional Arguments

Allow users to pass information into a script.

Visual:

User Input
↓
Argument 1
↓
Argument 2
↓
Argument 3

---

## Common Special Parameters

### $0

Current script name

### $1

First argument

### $2

Second argument

### $3

Third argument

### $#

Number of supplied arguments

### $?

Exit status of previous command

### $*

All arguments combined

---

## Validation

Expected:

3 Arguments

Received:

1 Argument

❌ Error

This prevents bad input.

---

## Exit Status

0
↓
Success

Anything Else
↓
Failure

---

## Solutionist Mindset

Professional scripts validate information before proceeding.
