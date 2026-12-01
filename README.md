# NetworkWalks Week 3 — Password Cracking with JTR & NW Tools

Cybersecurity & Ethical Hacking Program — NetworkWalks Academy

## Overview

This repo documents my completion of the two mandatory Week 3 project modules:

1. **PM1** — Password Cracking with John the Ripper (JTR)
2. **PM2** — Password Cracking with NetworkWalks Tools (browser-based)

Target file: `My Locked PDF1.pdf`

---

## PM1 — Password Cracking with John the Ripper

**Environment:** Kali Linux VM (VirtualBox), John the Ripper 1.9.0-jumbo-1

### Steps

1. Transferred `My Locked PDF1.pdf` into the Kali VM via VirtualBox drag-and-drop.
2. Verified JTR was installed:
   ```
   john
   ```
3. Located the hash-extraction script:
   ```
   locate pdf2john
   ```
4. Installed a missing dependency required by the script:
   ```
   pip install --user --break-system-packages pyhanko
   ```
5. Extracted the PDF's hash:
   ```
   pdf2john "My Locked PDF1.pdf" > hash1.txt
   ```
   Result: a hash starting with `$pdf$4*4*128*...`
6. Ran the dictionary attack:
   ```
   john hash1.txt
   ```
7. Verified the cracked password:
   ```
   john --show --format=PDF hash1.txt
   ```
8. Opened the PDF with the recovered password to confirm.

### Result

**Password:** `good-luck`
**Flag:** `nw{cybersecurity_flag_captured_2608}`

![Cracked PDF showing flag](screenshots/pm1_02_cracked_pdf_flag.png)

---

## PM2 — Password Cracking with NetworkWalks Tools

**Environment:** Firefox (Kali VM), NetworkWalks Hash Calculator + Password Cracker

### Steps

1. Uploaded `My Locked PDF1.pdf` to the [NetworkWalks Hash Calculator](https://networkwalks.com/hash-calculator/).
2. Confirmed it generated the same `$pdf$...` hash as `pdf2john` did in PM1.
3. Pasted the hash into the [NetworkWalks Password Cracker](https://networkwalks.com/password-cracker/).
4. Ran the attack with the built-in 100-password demo list — no match ("ACCESS DENIED").
5. Built and uploaded a custom, targeted wordlist to work around the small demo list.
6. Re-ran the attack — password matched successfully.

### Result

**Password:** `good-luck` (consistent with PM1, confirming both methods agree)

![Hash Calculator result](screenshots/pm2_01_hash_calculator.png)

![Password cracked successfully](screenshots/pm2_02_password_cracked.png)

---

## Summary

| Module | Tool | Method | Result |
|---|---|---|---|
| PM1 | John the Ripper | CLI dictionary attack | `good-luck` |
| PM2 | NetworkWalks Hash Calculator + Password Cracker | Browser-based dictionary attack | `good-luck` |

## Key Takeaways

- How a `$pdf$` hash is structured and extracted from a password-protected PDF.
- How dictionary attacks work, and why wordlist size/coverage directly affects crack success.
- Troubleshooting a missing Python dependency (`pyhanko`) for `pdf2john`.
- Cross-verifying a result using two independent tools (CLI vs. browser-based).

---

*Optional modules (AI-assisted Hexstrike MCP lab, Mediroza Hospital lab) were not attempted — only the two Essential modules are required for Week 3.*
