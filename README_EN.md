# 📱 Loneliness in a Digitalizing World: An End-to-End Categorical Data Analysis of Social Media Use and Perceived Loneliness

> **An end-to-end statistical research project built from scratch—featuring original questionnaire design, real-world field data collection ($n = 385$), and 9 distinct categorical data analysis methods implemented across R and IBM SPSS Statistics.**

Developed as the term project for **IST470 – Categorical Data Analysis** at **Hacettepe University, Department of Statistics**. Rather than relying on a pre-packaged benchmark dataset, we formulated our own research hypotheses, designed a custom survey instrument, collected primary data directly from campus, and cross-validated our findings through a full suite of categorical modeling techniques.

---

## 🎯 Research Motivation

Two assumptions are widely accepted among university students: *"Living away from home makes you lonely"* and *"Social media keeps people connected."* This study puts both claims to the test around one core question:

> **What truly shapes perceived loneliness among Hacettepe University (Beytepe Campus) students—physical living arrangements (living away from family in dorms/student housing) or daily digital consumption time?**

---

## 🛠️ End-to-End Research Workflow (From Scratch to Model)

This repository captures the complete lifecycle of an empirical statistical study:

1. **Original Survey Design:** Built an anonymous, KVKK-compliant **18-item online questionnaire** from scratch covering demographics, living arrangements, social media habits, and subjective loneliness perception.
2. **Sample Size Calculation & Field Collection:** For the Beytepe Campus population ($N \approx 50,000$), the theoretical minimum sample size at 95% confidence, 5% margin of error, and maximum variance ($p = q = 0.5$) was calculated as **381**. We exceeded this threshold and collected **$n = 385$ valid responses**.
3. **Dual-Platform Modeling:** Used **R** (`FactoMineR`, `vcd`, `DescTools`) for mosaic plots, Monte Carlo simulations, ordinal association measures, and perceptual correspondence mapping; and **IBM SPSS Statistics** for multivariate categorical modeling and hierarchical log-linear elimination.

---

## 📊 Sample Snapshot ($n = 385$)

- **Living Arrangements:** **65.7%** ($n = 253$) live away from family (dormitories or student houses), while **34.3%** ($n = 132$) live locally with family in Ankara.
- **Heavy Digital Consumption:** **84.7%** spend at least 2 hours/day on social media (`199` at 2–5h, `127` at 5+h, and only `59` at 0–2h).
- **Platform Dominance:** **Instagram (60.0%)** leads by a wide margin, followed by TikTok (15.6%) and Twitter/X (13.5%).
- **Loneliness Profile:** `212` students reported feeling *Moderately Lonely*, `145` *Not Lonely*, and `28` *Very Lonely*.

---

## 🔬 Statistical Methods & Key Findings

Instead of relying on a single test, we cross-validated our hypotheses using 9 complementary categorical methods:

| Method | Relationship Tested | Key Statistics | Core Finding |
| :--- | :--- | :--- | :--- |
| **2×2 Fisher's Exact Test** | Residence × Loneliness | $OR = 0.895$, 95% CI $[0.568,\; 1.414]$, $p = 0.658$ | **Not Significant:** Living away from home alone is not an independent risk factor for loneliness. |
| **3×3 Chi-Square & 10,000-Rep Monte Carlo** | SM Duration × Loneliness | $\chi^2 = 22.942$, $df = 4$, $p = 0.00013$ (MC $p < 0.001$) | **Strong Association:** A non-random, highly significant dependency exists between screen time and loneliness. |
| **Ordinal Association Measures** | SM Duration × Loneliness | Somers' $d = 0.216$, Gamma $= 0.386$, $\tau_b = 0.226$ ($p < 0.001$) | **Positive Direction:** Higher daily social media duration systematically aligns with higher perceived loneliness. |
| **Adjusted Residuals & Mosaic Plot** | Cell-Level Deviations | Low–Not Lonely ($d = +3.15$), High–Not Lonely ($d = -4.21$) | The association is driven by a sharp drop in "Not Lonely" students among heavy (5+h) users. |
| **Local Odds Ratio (Extremes)** | 0–2h vs. 5+h × Not vs. Very Lonely | **$OR = 7.966$**, 95% CI $[1.668,\; 38.034]$ | **~8× Odds Gap:** Low users have ~8× higher odds of reporting "Not Lonely" compared to heavy users. |
| **Correspondence Analysis (FactoMineR)** | 2D Perceptual Map | Dimension 1 explains **99.78%** of total inertia | Clear horizontal polarization separating *Low/Not Lonely* from *High/Very Lonely*. |
| **Ordinal Logistic Regression (PLUM)** | Age, Residence, Platform, Duration $\rightarrow$ Loneliness | $\chi^2 = 8.307$ ($p = 0.404$), Nagelkerke $R^2 = 0.026$, Parallel Lines $p = 0.508$ | Proportional odds holds, yet the multivariate model is not significant—loneliness extends beyond screen time alone. |
| **Hierarchical Log-Linear (8 Models)** | Residence × Duration × Loneliness | Final Model: `(Duration * Loneliness, Residence)`, $LR = 23.627$ ($p = 0.483$) | **Partial Independence:** Backward elimination drops all residence interactions, retaining only `Duration × Loneliness`. |
| **Poisson Row-Effects & Uniform Association** | Platform × Loneliness & Duration × Loneliness | Row Effects $S_1, S_2, S_3 > 0.05$; Uniform Score $= 0.167$ ($p = 0.138$) | Platform choice creates no significant row effect; duration–loneliness association is not strictly constant-rate linear. |

---

## 💡 The Big Picture: What Does This Tell Us?

- **Digital Consumption Over Physical Distance:** Contrary to expectations, living away from family does not independently elevate loneliness. Campus social networks and digital connectivity appear to buffer physical distance.
- **The Social Media Paradox:** Bivariate tests, mosaic plots, and correspondence maps consistently show that students spending 5+ hours daily on social media cluster heavily toward the loneliness pole.
- **A Multidimensional Reality:** The low explanatory power of the ordinal logistic model ($R^2 = 2.6\%$) and the non-significant uniform association model confirm that loneliness cannot be reduced to screen time alone—it is shaped by broader psychological, social, and personality factors.

---

## 📁 Repository Contents

- `presentation.pdf` — Full 34-page Turkish presentation featuring all charts, R/SPSS outputs, perceptual maps, and interpretations
- `survey_form.pdf` — Original 18-item anonymous, KVKK-compliant questionnaire designed from scratch
- `spss_output.pdf` — Complete SPSS output tables and syntax for PLUM,
