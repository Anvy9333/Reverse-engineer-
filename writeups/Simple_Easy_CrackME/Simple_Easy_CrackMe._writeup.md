# [Simple Easy CrackMe]

**Platform:** crackmes.one

**Difficulty:** 1.5

**Category:** Reverse Engineering

**Date solved:** 2026-11-30

**Tools:** Ghidra, wine

**Flag / Password:** `AGIGATOR`

**Author:** agigatorx

---

## Challenge
A C/C++ crackme challenge where we need to find the correct password!
- File name:`level1.exe` 
- Arch: x86-64 
- language: C/C++

## Analysis

Searching for strings

![alt text](image.png)

Variable definition and Switch to compute the password

![alt text](image-1.png)


## Solution

If the password length is equal to 8 the `switch` to compute  each character of the user input with the correct password character. If they all match then the password is accepted.


| Counter | switch case | password value |
|---------|-------------|----------------|
|0 | default | A |
|1 | 3 | G |
|2 | 2 | I |
|3 | 3 | G |
|4 | default | A |
|5 | 5 | T |
|6 | 6 | O |
|7 | 7 | R |

password : AGIGATOR

we use `wine` to test the password on kali 

![alt text](image-2.png)
