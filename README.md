<p align="center">
  <img alt="Khalanga — The Actuary Coder Crest" src="./style/logos/khalanga-crest.png" width="190" />
</p>

<h1 align="center">ASSA Subject A214 — Actuarial Economic Modelling</h1>

<p align="center">
  <strong>Khalanga — The Actuary Coder</strong> · Complete Intermediate Technical Study Notes, Formal Proofs, Visual Diagrams, Python Labs &amp; Beamer Slides · <strong>Actuarial Society of South Africa (ASSA)</strong>
</p>

<p align="center">
  <a href="https://thabangtheactuarycoder.github.io/ASSA-A214-Actuarial-Economic-Modelling/"><img src="https://img.shields.io/badge/Course%20Notes%20%26%20Slides-Read%20Online-C31330?style=flat-square" alt="Read Online" /></a>
  <img src="https://img.shields.io/badge/ASSA%20Syllabus-2027%20A214%20(CM2%20/%20BUS4028F)-4E5A7A?style=flat-square" alt="ASSA 2027 Syllabus" />
  <img src="https://img.shields.io/badge/Stack-Quarto%20%7C%20LaTeX%20%7C%20Python-1B7A78?style=flat-square" alt="Stack" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-C98A2B?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <em>&ldquo;All models are wrong, but some are useful.&rdquo;</em> &mdash; George E. P. Box
</p>

---

Complete Quarto Book and LaTeX Beamer lecture slide suite for **ASSA Subject A214 — Actuarial Economic Modelling**, aligned 100% to the **2027 ASSA Syllabus**, **UCT BUS4028F (Chapters 1–18, Tests & Exemption Exams 2020–2025)**, and **IFoA CM2A/CM2B Examiners' Reports (2023–2025)**.

- **Interactive Study Notes (GitHub Pages):** https://thabangtheactuarycoder.github.io/ASSA-A214-Actuarial-Economic-Modelling/
- **Compiled Lecture Slides (PDF):** [`pdf/`](./pdf/)
- **LaTeX Slide Sources:** [`slides/`](./slides/)
- **Quarto Book Sources:** [`notes/`](./notes/)

## Syllabus Alignment, UCT BUS4028F Crosswalk & Lecture Suite

| Deck | Part | 2027 Syllabus | UCT BUS4028F | Chapter | Slides PDF |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `L01_EMH_Utility_Theory` | Part I: Rational Economic Theory & Investment Risk (20%) | 1.1 – 1.2 | Ch. 1 – 2 | Efficient Markets & Expected Utility Theory | [PDF](./pdf/L01_EMH_Utility_Theory.pdf) |
| `L02_Measures_of_Investment_Risk` | Part I: Rational Economic Theory & Investment Risk (20%) | 2.1 – 2.2 | Ch. 3 | Measures of Investment Risk & Insurance Economics | [PDF](./pdf/L02_Measures_of_Investment_Risk.pdf) |
| `L03_Portfolio_Theory_CAPM_Factors` | Part II: Asset Valuations (30%) | 3.1 – 3.3 | Ch. 4 – 6 | Mean–Variance Portfolio Theory, CAPM & Factor Models | [PDF](./pdf/L03_Portfolio_Theory_CAPM_Factors.pdf) |
| `L04_Stochastic_Asset_Models_Ito` | Part II: Asset Valuations (30%) | 3.4 | Ch. 7 – 9 | Stochastic Asset Models, Brownian Motion & Itô Calculus | [PDF](./pdf/L04_Stochastic_Asset_Models_Ito.pdf) |
| `L05_Term_Structure_Credit_Risk` | Part II: Asset Valuations (30%) | 3.5 – 3.6 | Ch. 15 – 16 | Interest-Rate Models & Credit Risk | [PDF](./pdf/L05_Term_Structure_Credit_Risk.pdf) |
| `L06_Ruin_Theory` | Part III: Liability Valuations (20%) | 4.1 | Ch. 17 | Ruin Theory & Reinsurance Optimisation | [PDF](./pdf/L06_Ruin_Theory.pdf) |
| `L07_RunOff_Triangles_Guarantees` | Part III: Liability Valuations (20%) | 4.2 – 4.3 | Ch. 18 | Run-Off Triangles & Benefit Guarantees | [PDF](./pdf/L07_RunOff_Triangles_Guarantees.pdf) |
| `L08_Option_Bounds_Binomial_Trees` | Part IV: Option Theory (30%) | 5.1 – 5.2 | Ch. 10, 12, 14b | Arbitrage, Option Bounds & Binomial Lattices | [PDF](./pdf/L08_Option_Bounds_Binomial_Trees.pdf) |
| `L09_Black_Scholes_Greeks_Hedging` | Part IV: Option Theory (30%) | 5.3 | Ch. 11, 13, 14a | Black–Scholes PDE, Martingales & The Greeks | [PDF](./pdf/L09_Black_Scholes_Greeks_Hedging.pdf) |
| `L10_Past_Papers_Paper_B` | Part V: Past-Paper & Exam Mastery | All (CM2A + CM2B) | Exams 2020–2025 | Past-Paper Patterns, MCQ Traps & Paper B Modelling | [PDF](./pdf/L10_Past_Papers_Paper_B.pdf) |

## Building Locally

```bash
# Rebuild all LaTeX Beamer slide PDFs
make -B all

# Render Quarto Book (with Python 3.14 + Jupyter/Matplotlib)
cd notes && QUARTO_PYTHON=/opt/homebrew/bin/python3.14 quarto render
```

## License

Released under the [MIT License](./LICENSE) © 2026–2027 Thabang Bongani Junior Baloyi (*Khalanga — The Actuary Coder*).
