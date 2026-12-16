<p align="center">
  <img alt="Khalanga Heraldic Crest" src="./style/logos/khalanga-crest.png" width="190" />
</p>

<h1 align="center">ASSA Subject A214 — Actuarial Economic Modelling</h1>

<p align="center">
  <strong>Khalanga Actuarial Series</strong> · Intermediate Technical Study Notes, Proofs, Labs &amp; Beamer Slides · <strong>Actuarial Society of South Africa (ASSA)</strong>
</p>

<p align="center">
  <a href="https://thabangtheactuarycoder.github.io/ASSA-A214-Actuarial-Economic-Modelling/"><img src="https://img.shields.io/badge/Course%20Notes%20%26%20Slides-Read%20Online-C31330?style=flat-square" alt="Read Online" /></a>
  <img src="https://img.shields.io/badge/ASSA%20Syllabus-2027%20A214%20(CM2%20/%20CT8)-4E5A7A?style=flat-square" alt="ASSA 2027 Syllabus" />
  <img src="https://img.shields.io/badge/Stack-Quarto%20%7C%20LaTeX%20%7C%20Python%20%7C%20R-1B7A78?style=flat-square" alt="Stack" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-C98A2B?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <em>&ldquo;All models are wrong, but some are useful.&rdquo;</em> &mdash; George E. P. Box
</p>

---

Structured Quarto Book and LaTeX Beamer lecture slide suite for **ASSA Subject A214 — Actuarial Economic Modelling**, aligned 100% to the **2027 ASSA Syllabus** (Paper A (CM2A, 3h 20m online) + Paper B (CM2B, 1h 50m practical modelling)).

- **Interactive Study Notes (GitHub Pages):** https://thabangtheactuarycoder.github.io/ASSA-A214-Actuarial-Economic-Modelling/
- **Compiled Lecture Slides (PDF):** [`pdf/`](./pdf/)
- **LaTeX Slide Sources:** [`slides/`](./slides/)
- **Quarto Book Sources:** [`notes/`](./notes/)

## Syllabus Alignment & Lecture Suite

| Deck | Part | 2027 Syllabus | Chapter | Slides PDF |
| :--- | :--- | :--- | :--- | :---: |
| `L01_EMH_Utility_Theory` | Part I: Rational Economic Theory & Investment Risk (20%) | 1.1 – 1.2 | Efficient Markets & Expected Utility Theory | [PDF](./pdf/L01_EMH_Utility_Theory.pdf) |
| `L02_Measures_of_Investment_Risk` | Part I: Rational Economic Theory & Investment Risk (20%) | 2.1 – 2.2 | Measures of Investment Risk & Insurance Economics | [PDF](./pdf/L02_Measures_of_Investment_Risk.pdf) |
| `L03_Portfolio_Theory_CAPM_Factors` | Part II: Asset Valuations (30%) | 3.1 – 3.3 | Mean-Variance Portfolio Theory, CAPM & Factor Models | [PDF](./pdf/L03_Portfolio_Theory_CAPM_Factors.pdf) |
| `L04_Stochastic_Asset_Models_Ito` | Part II: Asset Valuations (30%) | 3.4 | Stochastic Asset Models, Brownian Motion & Itô Calculus | [PDF](./pdf/L04_Stochastic_Asset_Models_Ito.pdf) |
| `L05_Term_Structure_Credit_Risk` | Part II: Asset Valuations (30%) | 3.5 – 3.6 | Interest-Rate Models & Credit Risk | [PDF](./pdf/L05_Term_Structure_Credit_Risk.pdf) |
| `L06_Ruin_Theory` | Part III: Liability Valuations (20%) | 4.1 | Ruin Theory & Reinsurance Optimisation | [PDF](./pdf/L06_Ruin_Theory.pdf) |
| `L07_RunOff_Triangles_Guarantees` | Part III: Liability Valuations (20%) | 4.2 – 4.3 | Run-Off Triangles & Benefit Guarantees | [PDF](./pdf/L07_RunOff_Triangles_Guarantees.pdf) |
| `L08_Option_Bounds_Binomial_Trees` | Part IV: Option Theory (30%) | 5.1 – 5.2 | Arbitrage, Option Bounds & Binomial Lattices | [PDF](./pdf/L08_Option_Bounds_Binomial_Trees.pdf) |
| `L09_Black_Scholes_Greeks_Hedging` | Part IV: Option Theory (30%) | 5.3 | Black–Scholes PDE, Martingales & Greeks | [PDF](./pdf/L09_Black_Scholes_Greeks_Hedging.pdf) |
| `L10_Past_Papers_Paper_B` | Part V: Past-Paper & Exam Mastery | All (CM2A + CM2B) | Past-Paper Patterns, MCQ Traps & Paper B Modelling | [PDF](./pdf/L10_Past_Papers_Paper_B.pdf) |

## Building Locally

```bash
# Rebuild all LaTeX Beamer slide PDFs
make all

# Render Quarto Book
cd notes && quarto render
```

## License

Released under the [MIT License](./LICENSE) © 2026–2027 Thabang Bongani Junior Baloyi (*Khalanga Actuarial Series*).
