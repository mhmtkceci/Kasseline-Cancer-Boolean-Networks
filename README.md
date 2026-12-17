# Synthetic Lethality Discovery in Cancer Boolean Networks via Custom CDCL SAT Solving (`CA_QCA_CDCL`)

[![License](https://shields.io)](https://opensource.org)
[![Solver](https://shields.io)](#)
[![Proof Format](https://shields.io)](#)

* **Author:** Mehmet Keçeci
* **Date:** December 17, 2026
* **License:** Apache License 2.0

---

## 📖 Overview

This repository archives verified **DIMACS CNF** encodings, **DRAT/RUP** unsatisfiability certificates, and minimal synthetic lethality intervention targets discovered across **14 published cancer Boolean networks** using the custom **`CA_QCA_CDCL` (Kasseline)** SAT solver.

By encoding parallel steady-state constraints for both **mutated tumor cells** and **healthy cells**—while strictly protecting essential tumor suppressors (`TSG`) and core apoptotic executioners (`forbid_ko`)—the solver identifies minimal gene knockout combinations ($k = 1, 2, 3$) that selectively trigger apoptosis in cancer cells without harming healthy cells.

---

## 🔬 Key Verified Results (Clean Biological Filtering)

| Model ID | Nodes ($n$) | Minimal Intervention Size ($k$) | Identified Target(s) | Certificate Status |
| :--- | :---: | :---: | :--- | :---: |
| **051** | 70 | $k=1 \rightarrow$ `UNSAT`, $k=2 \rightarrow$ `SAT` | `['v_SMASE', 'v_TGFB']` | `DRAT VERIFIED` |
| **079** | 197 | $k=1 \rightarrow$ `UNSAT`, $k=2 \rightarrow$ `SAT` | `['v_PP2A', 'v_XIAP']` | `DRAT VERIFIED` |
| **083** | 133 | $k=1 \rightarrow$ `SAT` | `['v_AKT']` | `SAT VERIFIED` |
| **231** | 117 | $k=1 \rightarrow$ `SAT` | `['v_PI3K_c']` | `SAT VERIFIED` |
| **232** | 117 | $k=1 \rightarrow$ `UNSAT`, $k=2 \rightarrow$ `SAT` | `['v_GSK3B', 'v_KMT2D']` | `DRAT VERIFIED` |
| **234** | 117 | $k=1 \rightarrow$ `SAT` | `['v_STAT1']` | `SAT VERIFIED` |
| **100, 103, 200** | 21–69 | $k=1\dots3 \rightarrow$ `UNSAT` | *None within $k \le 3$* | `DRAT VERIFIED` |

---

## 📂 Repository Contents

* **`*cancer_proofs.zip`**: Complete archive containing the generated DIMACS CNF instances (`c*_k*.cnf`), solver execution logs (`*.json`), and formal DRAT unsatisfiability proofs (`c*_k*.drat`).
* **`scan_all_clean.py`**: Standalone Python encoder implementing:
  * Shunting-yard Boolean expression parsing,
  * Sequential counter cardinality constraints ($\le k$),
  * Biological safety filters (`TSG` and `forbid_ko` protection).

> **Note:** The core C++ source code of `CA_QCA_CDCL` (Kasseline) is withheld pending **SAT Competition 2027** submission.

---

## 📜 Citation & License

This work is licensed under the **Apache License 2.0**. If you use these CNF benchmarks, DRAT proofs, or biological findings in your research, please cite this repository and the associated Zenodo archive.
