---
title: "picoCTF - basic_mod2 Write-up"
date: 2026-12-16
draft: false
tags: ["picoCTF", "Cryptography", "Modular Arithmetic"]
---

- **Platform:** picoGym (picoCTF)
- **Category:** Cryptography
- **Difficulty:** Medium
- **Key Concept:** Encryption with Modular Inverse

Downloading the attached .txt file, we encounter a series of 2-3 digit numbers. The objective is getting a meaningful flag from what we have.

## Solving the Inverse Modular Challenge

In the description of CTF, we have been told that mod should be taken 41 and find the modular inverse of the result. In Python, `pow(n,-1,mod)` gets the modular inverse of a number. 

We can also see that after finding the result, we must map the result to the following character set:  1-26 are the alphabet, 27-36 are the decimal digits, and 37 is an underscore (\_). In short, to decrypt the given file, we have to find inverse modular's of the given numbers-taking mod to 41-and then mapping the output to the given character set. 

The following script is a solution for this CTF:

`import string`

`numbers = [145, 126, 356, 272, 98, 378, 395, 352, 392, 215, 446, 168, 180, 359, 51, 190, 404, 209, 185, 115, 363, 431, 103]`
`alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_"`

`flag = "".join(alphabet[pow(n, -1, 41) - 1] for n in numbers)`

Wrap it up in the picoCTF flag format.
