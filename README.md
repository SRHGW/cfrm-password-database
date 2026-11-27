# Password Wordlists Collection

A collection of cleaned, sorted, and deduplicated password dictionaries designed for **authorized penetration testing**, **password strength auditing**, and **cybersecurity research**.

## 🔒 Privacy & Compliance (Zero PII)

This repository strictly complies with GitHub's Acceptable Use Policies and data protection regulations (GDPR):
- **No Personally Identifiable Information (PII):** No email addresses, usernames, phone numbers, or identifiers are present in these files.
- **Isolated & Sorted Strings:** Files contain only raw strings sorted alphabetically, removing any link to an original source or individual.
- **Strict Filtering:** Entries have been sanitized (duplicates removed, email formats excluded, length filtered between 4 and 64 characters).

## 📂 Repository Contents

| File | Description |
| :--- | :--- |
| `cfrm wordlist collection #<number>.txt` | Deduplicated compilation grouping commonly used passwords. |

## 🛠 Quick Usage

### With Hashcat
```bash
hashcat -m 0 -a 0 hashes.txt "cfrm wordlist collection #1.txt"
```

### With John the Ripper
```bash
john --wordlist="cfrm wordlist collection #1.txt" hashes.txt
```

### Recombining Split Files (Linux / macOS)
If you downloaded multiple split parts (`wordlist_part_00.txt`, `wordlist_part_01.txt`, etc.), you can merge them locally:
```bash
cat wordlist_part_*.txt > full_wordlist.txt
```

## ⚠️ Legal Disclaimer

These resources are provided **strictly for educational, research, and authorized security auditing purposes**. 
Using these dictionaries to attempt unauthorized access to any computer system without explicit written permission from its owner is strictly illegal. The author assumes no responsibility for any malicious or unauthorized use.
