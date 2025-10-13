# 🧠 Propofol–TXA Infusion Analysis  
**Quantifying the Impact of Tranexamic Acid (TXA) on Propofol Administration Patterns in Surgical Anesthesia**

---

## 📘 Overview

This project investigates how **tranexamic acid (TXA)** administration affects **propofol infusion dynamics** during surgical anesthesia.  
We analyze electronic anesthesia records to compute dose rates, bolus frequencies, and phase-specific administration patterns across induction, maintenance, and emergence phases.

**Key Research Question:**  
> Do patients who receive TXA intraoperatively require different propofol infusion rates compared to those who do not?

---

## 🎯 Objectives

1. **Quantify propofol administration patterns** (total dose, mg/kg/min rates, and bolus frequency).  
2. **Compare propofol dynamics** between TXA and non-TXA patients across anesthesia phases.  
3. **Visualize and test** whether TXA administration significantly alters propofol usage patterns.  

---
 
 > **Note:**  
> The `data/raw/` and `data/processed/` folders are tracked as empty directories (via `.gitkeep`)  
> to preserve the folder structure, but **all data files are ignored** for privacy and size reasons.

---

## ⚙️ Setup

**Clone the repository**
```bash
git clone https://github.com/Once28/propofol-txa-infusion-study.git
cd propofol-txa-infusion-study 
```

---

## 🚀 Usage
Typical workflow:

Place raw data files into data/raw/

Run preprocessing scripts from src/ to generate cleaned data in data/processed/

Analyze or visualize results in the notebooks/ directory

---

🧠 Notes

Large data files (>100MB) are not committed to GitHub to comply with size limits.

You can recreate or download data locally before running the scripts.