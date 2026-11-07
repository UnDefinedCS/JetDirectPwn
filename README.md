# Jet-Direct Pwn Challenge

## ⚠️Responsible Usage Notice
This project is intended for educational and authorized security testing purposes only.
Unauthorized use of this program against systems you do not own or have explicit permission
to test is strictly prohibited and may be illegal. Always obtain proper authorization before
running any form of penetration testing or exploitation activity. The creator assumes no
liability for misuse or damage caused by improper or unlawful use of this software.

## About
While participating in a CTF challenge I needed to attack a program simulating a HP Printer,
attacking printers is new to me despite that I enjoy a challenge. I enjoyed this challenge
as it took me on an adventure about learning PJL and how to craft these packets the printer
parses and executes; this is inspired by `CVE-2017-2741`, but this is not a POC for that
vulnerability.

## Usage
Running the mock printer-service locally
```console
python3 jetprinter.py <PORT> <ROOT_DIR>
```
