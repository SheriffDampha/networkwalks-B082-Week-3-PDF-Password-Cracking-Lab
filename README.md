 **Instructor:** Waqas Karim, CCIE

## 🎯 Objective

Practice recovering passwords from encrypted PDF files using dictionary attacks, and understand the mechanics behind tools like *John the Ripper*.

## 🛠️ Tools Used

- **[Hash Calculator](https://networkwalks.com/hash-calculator/)** — extracts a `pdf2john` / hashcat-compatible hash (`$pdf$...`) from an encrypted PDF, parsed entirely client-side (no upload required)
- **[Password Cracker (Dictionary Attack)](https://networkwalks.com/password-cracker/)** — hashes each word in a wordlist and compares it against the target hash until a match is found
- **Wordlists** — JTR default `password.txt`, and a built-in 100-word list

## 📋 Methodology

**Step 1 — Extract the hash**

Each locked PDF is uploaded to the Hash Calculator (parsed locally, nothing leaves the browser). It returns a `pdf2john`/hashcat-compatible hash along with the encryption revision, version, and key length.

<img width="960" height="504" alt="screenshot_hash_calculator_pdf2" src="https://github.com/user-attachments/assets/9a820461-17c9-4e8c-9781-31f12177757b" />


**Step 2 — Run the dictionary attack**

The extracted hash is pasted into the Password Cracker, which hashes every word in a wordlist and checks it against the target hash — the same logic John the Ripper uses under the hood.

<img width="1920" height="1008" alt="screenshot_password_cracker_pdf1" src="https://github.com/user-attachments/assets/1fbde633-df64-4bad-a66f-08219bb5e47c" />


**Step 3 — Unlock and validate**

Once a match is found, the recovered password is entered into the PDF's "Document Open Password" prompt to confirm it unlocks the file.

 <img width="383" height="114" alt="screenshot_password_dialog_pdf1" src="https://github.com/user-attachments/assets/d4a1760e-1ef3-4b4c-8ed9-11bc9cb8c96a" />


**Step 4 — Capture the flag**

Each unlocked PDF reveals a completion flag confirming the exercise was completed successfully.

<img width="1920" height="1008" alt="screenshot_pdf2_flag_captured" src="https://github.com/user-attachments/assets/0731a980-18f2-4443-aa6d-91f090e44a1a" />


## ✅ Results

| File | Wordlist Used | Status |
|---|---|---|
| My Locked PDF1.pdf | JTR default `password.txt` | ✅ Cracked |
| My Locked PDF2.pdf | Built-in wordlist | ✅ Cracked |
| My Locked PDF3.pdf | Built-in wordlist | ✅ Cracked |

## 💡 Lessons Learned

- Dictionary attacks are fast against weak/common passwords — cracked in seconds with a small wordlist
- PDF encryption strength (revision, version, key length) matters, but is meaningless if the password itself is weak
- This is the exact underlying logic tools like John the Ripper and hashcat use at scale — understanding it manually builds real intuition, not just tool dependency

**Tools:** [Hash Calculator](https://networkwalks.com/hash-calculator/) • [Password Cracker](https://networkwalks.com/password-cracker/)

---

*Part of an ongoing cybersecurity internship series. All PDFs used were provided as authorized training material. Recovered passwords and flag values have been redacted from screenshots above — the demonstrated methodology is unaffected.*
