# 🧬 CA-QCA-CDCL — Formal Analysis of Cancer Boolean Networks

### SAT-Based Fixed-Point Enumeration and Formal Verification Using Kasseline

![License](https://img.shields.io/badge/License-Apache_2.0-blue)
![Solver](https://img.shields.io/badge/Solver-Kasseline-purple)
![Models](https://img.shields.io/badge/Boolean_Networks-14-green)
![Verification](https://img.shields.io/badge/Verification-DRAT%20%7C%20RUP-orange)
![Research](https://img.shields.io/badge/Status-Experimental_Research-informational)

---

## 📋 Project Information

| Property | Description |
|---|---|
| **Author** | Mehmet Keçeci |
| **Solver** | CA-QCA-CDCL (Kasseline) |
| **Research Area** | Computational Biology & Formal Verification |
| **Methodology** | Boolean Networks, SAT Solving, Fixed-Point Enumeration |
| **Dataset** | 14 Cancer-Related Boolean Networks |
| **Certificate Formats** | DRAT / RUP |
| **License** | Apache License 2.0 |

---

## 📖 Overview

This repository presents a computational investigation of cancer-related Boolean regulatory networks using **CA-QCA-CDCL (Kasseline)**, a custom SAT solver developed by Mehmet Keçeci.

The project explores the application of formal verification and propositional satisfiability techniques to biological network analysis.

The primary objectives are:

- Enumerating steady states of Boolean regulatory networks.
- Translating biological Boolean rules into DIMACS CNF.
- Verifying candidate solutions against mathematical constraints.
- Investigating the completeness of fixed-point enumeration.
- Producing independently checkable mathematical certificates.
- Evaluating custom SAT-solving techniques on biological models.

All results are computational and model-dependent.

---

## 🧠 Mathematical Framework

### 1. Boolean Network Representation

A Boolean regulatory network with \(n\) nodes is represented by the mapping

$$
F : \{0,1\}^{n} \rightarrow \{0,1\}^{n}
$$

Each node represents a Boolean state governed by a regulatory function.

$$
x_i(t+1) = f_i(x_1(t), \ldots, x_n(t))
$$

### 2. Fixed-Point Identification

A fixed point is a state that remains unchanged under the network's update functions.

$$
F(x) = x
$$

The corresponding Boolean formula is

$$
\Phi(x) = \bigwedge_{i=1}^{n}
(x_i \leftrightarrow f_i(x))
$$

This formulation enables fixed-point identification through SAT solving.

### 3. Complete Enumeration

Previously discovered fixed points can be excluded through blocking clauses.

For a previously identified state \(s\),

$$
B_s(x) =
\bigvee_{i=1}^{n}(x_i \neq s_i)
$$

The remaining search space is represented by

$$
\Phi_{\mathrm{remaining}} =
\Phi \land \bigwedge_{s \in S} B_s
$$

An independently verified UNSAT result for the remaining formula establishes enumeration completeness, provided that the encoding and blocking clauses correctly represent the original network and the enumerated states are valid.

---

## 🔬 Biological Models

The experimental archive contains 14 cancer-related Boolean network models.

| Model ID | Model Format | CNF Available |
|---|---|---|
| 051 | BNET | ✅ |
| 061 | BNET | ✅ |
| 079 | BNET | ✅ |
| 083 | BNET | ✅ |
| 092 | BNET | ✅ |
| 100 | BNET | ✅ |
| 103 | BNET | ✅ |
| 137 | BNET | ✅ |
| 200 | BNET | ✅ |
| 211 | BNET | ✅ |
| 231 | BNET | ✅ |
| 232 | BNET | ✅ |
| 234 | BNET | ✅ |
| 237 | BNET | ✅ |

Individual experimental outcomes and verification records are available within the archive.

---

## 📊 Experimental Artifacts

The published archive contains the following research artifacts.

| Artifact | Count | Purpose |
|---|---:|---|
| Boolean Network Models | 14 | Original regulatory rules |
| DIMACS CNF Files | 25 | SAT-encoded mathematical constraints |
| DRAT Certificates | 22 | UNSAT proof artifacts |
| RUP Certificates | 11 | Additional proof artifacts |
| Verification Records | 22 | Recorded proof-checking results |
| Assignment Files | 13 | Candidate Boolean assignments |
| JSON Files | 65 | Experimental metadata and solver statistics |
| JSONL Files | 14 | Enumerated state records |
| Log Files | 44 | Execution and verification logs |

**Total archived Boolean networks — 14**

**Verification records containing `s VERIFIED` — 22**

These counts describe archived artifacts. Multiple certificates may correspond to the same underlying mathematical instance.

---

## ⚙️ Solver Architecture

### CA-QCA-CDCL (Kasseline)

Kasseline is an independently developed experimental SAT-solving framework designed to investigate hybrid approaches to propositional satisfiability.

Its broader architecture explores:

- Conflict-Driven Clause Learning (CDCL)
- Structural Formula Analysis
- Adaptive Search Strategies
- Boolean Constraint Processing
- Algebraic Reasoning
- Specialized Search Engines
- Proof-Producing SAT Solving
- Independent Solution Verification

The experimental archive also includes Kissat-related artifacts for comparative analysis.

> **Source Code Availability**
>
> The core C++ implementation of Kasseline is currently withheld pending a planned SAT Competition 2027 submission. The published mathematical instances and archived certificates remain available for independent inspection.

---

## 🛡️ Formal Verification

The project distinguishes between three levels of verification.

| Verification Level | Description |
|---|---|
| **SAT Verification** | Checking whether an assignment satisfies the encoded CNF |
| **UNSAT Verification** | Checking a mathematical certificate against its corresponding CNF |
| **Model Verification** | Checking whether a candidate state satisfies the original Boolean regulatory rules |

### Independent Proof Checking

Compatible DRAT and RUP certificates can be checked using `drat-trim`.

```bash
drat-trim instance.cnf proof.drat
```

A successful verification produces:

```text
s VERIFIED
```

Certificates must be checked against their corresponding CNF instances.

Formal proof verification establishes mathematical properties of the encoded formula. The biological interpretation depends on the validity of the underlying model and its encoding.

---

## 📂 Repository Structure

```text
ca-qca-cdcl-cancer-synthetic-lethality/
│
├── README.md
├── LICENSE
└── cancer_proofs.zip
    └── cancer14-wm9p44yk/
        ├── 051/
        ├── 061/
        ├── 079/
        ├── 083/
        ├── 092/
        ├── 100/
        ├── 103/
        ├── 137/
        ├── 200/
        ├── 211/
        ├── 231/
        ├── 232/
        ├── 234/
        └── 237/
```

### Artifact Descriptions

| File | Description |
|---|---|
| `model.bnet` | Boolean regulatory network |
| `fixed.cnf` | Fixed-point SAT encoding |
| `remaining.cnf` | Remaining search-space encoding |
| `states.jsonl` | Enumerated Boolean states |
| `nodes.json` | Network node information |
| `solver.json` | Solver statistics |
| `proof.rup` | RUP proof artifact |
| `kasseline.drat` | Kasseline proof artifact |
| `kissat.drat` | Kissat proof artifact |
| `*.check` | Proof verification records |
| `*.log` | Experimental execution logs |

File availability varies across individual models.

---

## 🎯 Research Objectives

This project investigates the potential of formal mathematical reasoning in computational systems biology.

### Current Research

- [x] Boolean network analysis
- [x] Fixed-point SAT encoding
- [x] Multi-model experimental evaluation
- [x] Fixed-point enumeration experiments
- [x] Mathematical certificate generation
- [x] Independent proof-checking records
- [x] Public experimental artifact publication

### Future Research

- [ ] Complete encoding reproducibility
- [ ] Larger biological network benchmarks
- [ ] Attractor and reachability analysis
- [ ] Robustness analysis across model assumptions
- [ ] Comparative solver benchmarking
- [ ] Formal investigation of synthetic lethality hypotheses
- [ ] Independent biological validation

---

## ⚠️ Scientific Scope and Limitations

This repository is intended for computational and mathematical research.

The published results establish properties of specific Boolean network encodings.

They do not establish:

- A clinically validated cancer treatment.
- Experimental evidence of therapeutic effectiveness.
- Drug safety or efficacy.
- Selective elimination of cancer cells in living organisms.
- A universal solution to cancer.
- Clinical validation of synthetic lethality targets.

Boolean regulatory networks are abstractions of biological systems. Their predictions require independent experimental validation.

**No clinical or medical decisions should be based on these computational results.**

---

## 🔗 Related Resources

- [Biodivine Boolean Models](https://github.com/sybila/biodivine-boolean-models)
- [Kissat SAT Solver](https://github.com/arminbiere/kissat)
- [DRAT-trim](https://github.com/marijnheule/drat-trim)
- [SAT Competition](https://satcompetition.github.io/)

---

## 📜 Citation

If you use the experimental artifacts from this repository in your research, please cite:

```bibtex
@misc{kececi2026kasseline,
  author = {Mehmet Keçeci},
  title = {CA-QCA-CDCL: Formal Analysis of Cancer Boolean
           Networks via SAT-Based Fixed-Point Enumeration},
  year = {2026},
  url = {https://github.com/mhmtkceci/ca-qca-cdcl-cancer-synthetic-lethality}
}
```

---

## 📄 License

Original contributions are distributed under the Apache License 2.0.

Third-party biological models and external software remain subject to their respective licenses and attribution requirements.

---

## 👨‍💻 Author

**Mehmet Keçeci**

Independent Researcher & Developer of CA-QCA-CDCL (Kasseline)

Research interests:

- Automated Reasoning
- Boolean Satisfiability
- Formal Verification
- Computational Biology
- Mathematical Optimization
- Hybrid Solver Architectures

---

<div align="center">

**CA-QCA-CDCL — Kasseline**

*Exploring biological complexity through formal mathematical reasoning.*

</div>
