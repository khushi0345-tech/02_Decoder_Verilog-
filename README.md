# 3-to-8 Decoder using Verilog HDL

## 📖 Overview

This project implements a **3-to-8 Decoder** using **Verilog HDL**. The design converts a 3-bit binary input into an 8-bit one-hot encoded output, where only one output line is asserted for each valid input combination.

---

## ✨ Features

- Combinational logic implementation
- Case statement based design
- Synthesizable Verilog HDL code
- Independent Verilog testbench
- Verified using simulation waveform

---

## 📂 Project Structure

```
02_Decoder_Verilog
│
├── decoder.v
├── decoder_tb.v
├── decoder_waveform.png
└── README.md
```

---

## ⚙️ Input and Output

### Input

| Signal | Width | Description |
|--------|------|-------------|
| in | 3 bits | Binary input |

### Output

| Signal | Width | Description |
|--------|------|-------------|
| out | 8 bits | One-hot decoded output |

---

## 📊 Truth Table

| Input | Output |
|------|------------|
|000|00000001|
|001|00000010|
|010|00000100|
|011|00001000|
|100|00010000|
|101|00100000|
|110|01000000|
|111|10000000|

---

## 🧪 Simulation

The testbench applies all possible 3-bit input combinations and verifies the corresponding decoded outputs.

Simulation waveform:

(Add decoder_waveform.png here)

---

## 🛠️ Tools Used

- Verilog HDL
- Vivado Simulator

---

## 📚 Concepts Used

- Combinational Logic
- Decoder
- Case Statement
- Testbench Development

---

## 👩‍💻 Author

Khushi Garg
