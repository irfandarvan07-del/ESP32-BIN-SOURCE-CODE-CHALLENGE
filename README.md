# 🔓 ESP32 BIN → SOURCE CODE CHALLENGE

**Author:** Irfan  
**Prize:** ₹200 (INR)  
**Platform:** ESP32 (ESP32-WROOM-32)  
**Status:** OPEN CHALLENGE

---

## 📌 Challenge Statement

You are given a **compiled ESP32 firmware (.bin)** file that was flashed using a **web flasher**.

### 🎯 Objective
> Convert the given `.bin` firmware back into usable, human-readable **source code**  
(Arduino / ESP-IDF / PlatformIO — any is acceptable)

---

## 🧠 Background

- Firmware runs on **ESP32**
- Uses:
  - nRF24L01 (SPI)
  - OLED display
- Flashed via **web flasher**
- Original source code is **not provided**
- GPIO pins and logic are **hard-coded inside the binary**

The claim:
> “It is impossible to recover original source code from a compiled `.bin` file.”

This repository exists to **challenge that claim**.

---

## 🧪 What Counts as a VALID Solution

To win the prize, you must provide **ALL** of the following:

### ✅ Mandatory Requirements
- Reconstructed **source code** (not pseudocode)
- Code must:
  - Compile successfully
  - Be flashable to ESP32
  - Reproduce **core behavior** of the original firmware
- Clear explanation of:
  - Tools used
  - Reverse-engineering approach
  - Limitations (if any)

### ❌ What Does NOT Count
- Hex dumps only
- Decompiled assembly without source
- Guesswork code
- Explanations saying “this is impossible”
- Editing the `.bin` without producing source code

---

## 🛠️ Allowed Tools
You MAY use:
- Ghidra
- IDA Pro
- ESP32 toolchain
- Any reverse-engineering tools
- Linux / Windows / macOS

You MAY NOT:
- Ask for the original source code
- Ask the author for hints
- Use leaked or private code

---

## 🏆 Prize

- **₹200 INR**
- Paid via:
  - UPI / Google Pay / PhonePe
- Winner gets:
  - Public credit in this repository
  - Recognition for solving a “claimed-impossible” task

---

## ⚠️ Disclaimer

This challenge is for **educational and research purposes only**.

- No malicious intent
- No firmware ownership dispute
- No commercial misuse

---

## 📤 How to Submit

1. Fork this repository
2. Add your reconstructed source code
3. Add a `SOLUTION.md` explaining your approach
4. Open a Pull Request

---

## 📅 Status
🟢 **OPEN**

No valid solution submitted yet.

---

## ✍️ Author Statement

> “If converting a compiled ESP32 `.bin` back into usable source code is truly possible,  
this challenge is your chance to prove it.”

— **Irfan**
