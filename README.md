# Codes_DCCA_JMVA

Reproducible R code, datasets, simulation outputs, and figures for the paper:

> Prass, T. S., & Pumi, G. (2021). *On the behavior of the DFA and DCCA in trend-stationary processes*. **Journal of Multivariate Analysis**, 182, 104703. https://doi.org/10.1016/j.jmva.2020.104703

> **Status:** All simulation scripts, pre-computed Monte Carlo outputs, and figures for the main text and Supplementary Material have been reviewed and organized. All scripts are compatible with `DCCA >= 1.0.0`.

Run the scripts from the repository root.

---

## Scripts

Pre-computed Monte Carlo outputs are already included in `results/`, so the simulation scripts (`02`, `04`, and the simulation block of `06`) only need to be run if you wish to regenerate the raw outputs from scratch.

| File | Description |
|---|---|
| `01 - Illustrative figures.R` | Generates the conceptual and illustrative figures in Sections 2 and 3 of the main paper: `figures/seriesXandR.pdf` (Figure 1: original series $`X_t`$ and integrated series $`R_t`$), `figures/seriesXandRResiduals.pdf` (Figure 2: overlapping vs. non-overlapping boxes, local polynomial fits, and detrended residuals), `figures/DfaDcca.pdf` (Figure 3: empirical vs. theoretical $`F^2_{k,\text{DFA}}(m)`$, $`F_{\text{DCCA}}(m)`$, and $`\rho_{\text{DCCA}}(m)`$), and `figures/fDfaDccam10.pdf` (box-level detrended variances and covariances). |
| `02 - Simulation - Polynomial order and m fixed.R` | Runs two Monte Carlo experiments ($`1{,}000`$ replications each): (1) effect of polynomial detrending order $`\nu \in \{0, 2, 5\}`$ for large windows $`m \in \{1000, 1010, \dots, 1100\}`$ ($`n = 2{,}000`$) under independent $`\text{AR}(1)`$ and $`\text{MA}(1)`$ processes; and (2) consistency as $`n`$ increases from $`500`$ to $`10{,}000`$ for fixed $`m = 100`$ under two i.i.d. series and under independent $`\text{AR}(1)`$ and $`\text{MA}(1)`$ series. Saves raw outputs to `results/part1_nu_mfixed/`. |
| `03 - Figures - Polynomial order and m fixed.R` | Reads `results/part1_nu_mfixed/` and produces: (1) `figures/figNu025.pdf` (Figure 4 in the main paper: boxplots for $`\nu \in \{0, 2, 5\}`$ and pairwise differences between $`\nu = 2`$ and $`\nu = 5`$); and (2) `figures/c1mfixed.pdf` and `figures/c2mfixed.pdf` (Figure S2 in the Supplementary Material: $`\rho_{\text{DCCA}}(100)`$ vs. $`n`$). |
| `04 - Simulation - Scenarios 1 to 4.R` | Runs $`1{,}000`$ Monte Carlo replications ($`n = 2{,}000`$, $`m \in \{3, 5, \dots, 101\}`$, $`\nu = 0`$) across all 10 short-memory configurations of Scenarios 1 to 4 in Section 1 of the Supplementary Material (independent i.i.d. and $`\text{AR}(1)/\text{MA}(1)`$ processes, signal-plus-noise models, correlated bivariate white noise with $`\rho \in \{0.5, 0.8\}`$, $`\text{MA}(20)`$ and $`\text{AR}(1)`$ cross-correlation structures, and common $`\text{AR}(1)`$ innovations driving $`\text{AR}(1)`$ or $`\text{MA}(1)`$ filters). Saves outputs to `results/part2_scenarios/`. |
| `05 - Figures - Scenarios 1 to 4.R` | Reads `results/part2_scenarios/`, computes exact finite-$`m`$ theoretical expectations via `DCCA::rhoE()`, and generates all figures in Section 1 of the Supplementary Material: `figures/cn1a.pdf`, `cn1b.pdf` (Figure S1), `cn2cor5.pdf`, `cn2cor8.pdf`, `cn2a.pdf`, `cn2b.pdf` (Figure S3), and `cn3a.pdf`, `cn3b.pdf`, `cn4a.pdf`, `cn4b.pdf` (Figure S4). |
| `06 - Simulation and Figure - Overlap comparison.R` | Compares $`\rho_{\text{DCCA}}(m)`$ computed with overlapping versus non-overlapping boxes ($`n = 100`$, $`m \in \{3, \dots, 25\}`$, $`1{,}000`$ replications) under the $`\text{MA}(20)`$ cross-correlation scenario. Reads/writes `results/overlap/` and produces `figures/comparison.pdf` (Figure S5 in the Supplementary Material). |
| `07 - Empirical application.R` | Empirical analysis of Bitcoin (`BTC`) and four stock market indices (`BVSP`, `DJI`, `GSPC`, `IXIC`) from October 18, 2010 to December 30, 2019 ($`n = 2{,}217`$ common trading days), evaluating log-returns and absolute log-returns across $`m \in \{3, 5, \dots, 299\}`$. Saves processed series in `results/application/` and produces `figures/scatter.pdf` (Figure S6), `figures/dfas.pdf` (Figure S7), `figures/dccas.pdf` (Figure S8), and `figures/rhodccas.pdf` (Figure S9). |

### Key Helper Functions

| Function | Script | Description |
|---|---|---|
| `plot_series()`, `add_bracket()`, `plot_fluct_comp()`, `compute_box_series()`, `plot_box_level()` | `01 - Illustrative figures.R` | Reusable plotting and computation helpers for time series panels, box brackets, empirical vs. theoretical fluctuation curves, and box-level detrended statistics $`f_{\text{DFA}}(m, i)`$ and $`f_{\text{DCCA}}(m, i)`$. |
| `read_sim_stack()`, `plot_nu_box()`, `build_stat_row()`, `plot_mfixed()` | `03 - Figures - Polynomial order and m fixed.R` | Loads simulation outputs by polynomial order $`\nu \in \{0, 2, 5\}`$, builds each 4-panel row of Figure 4 (including the $`\nu = 2`$ minus $`\nu = 5`$ difference panel), and plots fixed-$`m`$ boxplots across sample sizes $`n`$. |
| `run_curve()`, `save_rep()` | `04 - Simulation - Scenarios 1 to 4.R` | Evaluates $`F^2_{1,\text{DFA}}(m)`$, $`F^2_{2,\text{DFA}}(m)`$, $`F_{\text{DCCA}}(m)`$, and $`\rho_{\text{DCCA}}(m)`$ across the window grid $`m`$ for a single Monte Carlo replication and appends the result to the scenario output files. |
| `polyinv.ar()`, `poly.prod()`, `cov_matrix_ma()`, `ccv_matrix_common_innov()`, `ccv_matrix_unidirectional()`, `plot_scenario()` | `05 - Figures - Scenarios 1 to 4.R` | Computes $`\text{MA}(\infty)`$ weights by polynomial inversion/multiplication, constructs the exact $`(m_{\max}+1)\times(m_{\max}+1)`$ auto- and cross-covariance matrices $`\Gamma_1, \Gamma_2, \Gamma_{12}`$, evaluates `DCCA::rhoE()`, and renders each 4-panel scenario figure. |
| `read_close()`, `compute_all_curves()`, `plot_dfa_col()`, `build_5x5_matrix()` | `07 - Empirical application.R` | Reads and aligns the raw price series, computes DFA, DCCA, and $`\rho_{\text{DCCA}}`$ curves across all 5 series and 10 pairs, and assembles the multi-panel and $`5\times 5`$ matrix figures. |

---

## Data and Results

| Path | Description |
|---|---|
| `data/` | Raw Yahoo Finance daily price series (`BTC-USD.csv`, `BVSP.csv`, `DJI.csv`, `GSPC.csv`, `IXIC.csv`) and dataset description (`Description.txt`). |
| `results/part1_nu_mfixed/` | Pre-computed simulation outputs from `02 - Simulation - Polynomial order and m fixed.R`. |
| `results/part2_scenarios/` | Pre-computed simulation outputs from `04 - Simulation - Scenarios 1 to 4.R`. |
| `results/overlap/` | Pre-computed overlapping vs. non-overlapping simulation outputs from `06 - Simulation and Figure - Overlap comparison.R`. |
| `results/application/` | Aligned log-returns (`Returns_rev1.csv`) and empirical DFA, DCCA, and $`\rho_{\text{DCCA}}`$ curves (`Rev1_2020_*.csv`) generated by `07 - Empirical application.R`. |
| `figures/` | All PDF figures for the main paper (Figures 1–4) and Supplementary Material (Figures S1–S9). |

---

## Requirements

- **R** ($`\ge 4.2`$)
- **DCCA** ($`\ge 1.0.0`$) — [CRAN](https://CRAN.R-project.org/package=DCCA)
- **CRAN packages:** `ggplot2`, `ggpubr`, `ggforce`, `gridExtra`, `patchwork`, `dplyr`, `tidyr`, `purrr`, `reshape2`, `lattice`, `MASS`

## Citation

If you use this code, please cite:

```bibtex
@article{prass2021dcca,
  title   = {On the behavior of the DFA and DCCA in trend-stationary processes},
  author  = {Prass, Taiane Schaedler and Pumi, Guilherme},
  journal = {Journal of Multivariate Analysis},
  volume  = {182},
  pages   = {104703},
  year    = {2021},
  doi     = {10.1016/j.jmva.2020.104703}
}
```
