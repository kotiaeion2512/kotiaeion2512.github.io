---
title: picoCTF - Trivial Flag Transfer Protocol Write-up
date: 2026-12-16
draft: false
tags:
  - "#picoCTF"
  - "#forensics"
  - "#TFTP"
  - "#steganography"
  - "#pcap"
---

- **Platform:** picoGym (picoCTF)
- **Category:** Forensics
- **Difficulty:** Medium
- **Key Concept:** Steganography

Downloading the given file, we can realize that it is a PCAP file and able to rebuild it via Wireshark.

## Extracting files

Once we rebuild the files within the given packet, 5 files appear:`program.deb`, three image files, and `PLAN` which is a ASCII text. We will examine each of them carefully.

`PLAN` includes a text that is ciphered with ROT13 algorithm. Deciphered text explains a plan that tells us the flag was hidden in one of the three images. Also, a password unfolds. As we recall, these elements impliy that steganography is involved. 

Once we inspect `program.deb` and discovered the binary `steghide` buried into the program, our estimate clarifies: We need to find the hidden message kept in the image files. One of the three files leads us to the flag.

