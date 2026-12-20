---
title: "picoCTF - Eavesdrop Write-up"
date: 2026-12-20
draft: false
tags:
  - picoCTF
  - Forensics
  - PCAP
  - Wireshark
  - OpenSSL
  - Netcat
---

- **Platform:** picoGym (picoCTF)
- **Category:** Forensics
- **Difficulty:** Medium
- **Key Concept:** Unencrypted TCP/Netcat traffic analysis & 3DES decryption

In this challenge, we are given a .pcap network capture file. We need to figure out what the flag is using our Wireshark knowledge.

## Reading the Messages

In the file, the most conspicuous packets are TCP packets. We can read info column of the interface to get to know from which port the packet was sent, however, there is a much easier way to find out these information: Wireshark has the feature "Conversations" that allows us to read and examine packets orderly. We can use this with Statistics - Conversations. 

Once we examined the files, the packet sent from port 9001 stands out. In the packet, there is a whole unencrypted dialogue. In the dialogue, we can grasp that one of the persons wants a decrypted file. Good news is dialogue also includes the command to decrypt the file. 

`Could you transfer the file to me again?`

`Oh great. Ok, over 9002?`

These lines explain that we need to look around a file sent from 9002. As expected, there is file that looks gibberish with ASCII. So, we download the file and try the to use the command we found on the file. The created file contains the flag