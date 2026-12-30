<h1 align="center">Australian Rainfall Dynamics</h1>

<p align="center">
  <a href="https://www.r-project.org/"><img src="https://img.shields.io/badge/R-4.5.x-276dc3?logo=R&logoColor=white" alt="R"></a>
  <a href="https://quarto.org/"><img src="https://img.shields.io/badge/Quarto-1.5%2B-3776ab?logo=quarto&logoColor=white" alt="Quarto"></a>
  <a href="https://chrisolande.github.io/australian-rainfall-dynamics/"><img src="https://img.shields.io/badge/Report-Live%20Site-0f766e" alt="Live Report"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e" alt="License"></a>
</p>

Zero-Inflated Gamma GLMM (`glmmTMB`) for daily precipitation occurrence and intensity across 49 Australian weather stations (`142,199` observations, `64.05%` zeros), pooled with Rubin's Rules across five multiply-imputed datasets. **[Read the full report](https://chrisolande.github.io/australian-rainfall-dynamics/).**

## Validation (`M6` Final Model)

| Metric | Value |
| --- | :---: |
| Occurrence AUC | `0.813` |
| Youden threshold | `0.6246` |
| Brier Score / Skill Score | `0.1654` / `0.2819` |
| MAE (all days / rain days) | `2.760 mm` / `5.607 mm` |
| RMSE (all days / rain days) | `7.567 mm` / `12.263 mm` |
| DHARMa dispersion | `p = 0.152` |
| Zero-inflation ratio | `1.00` (`p = 0.512`) |

### Model Progression

| Model | Specification | AIC | Delta AIC |
| --- | --- | ---: | ---: |
| `M0` | Null baseline | `461,669.7` | - |
| `M1` | Moisture and pressure dynamics | `425,731.4` | `-35,938.3` |
| `M2` | Seasonality and day-to-day persistence | `412,920.9` | `-12,810.5` |
| `M3` | Accumulated weather history | `408,915.1` | `-4,005.8` |
| `M4` | Thermodynamic energy and Rain Corner interaction | `407,848.8` | `-1,066.3` |
| `M5` | Circular wind vectors | `407,066.6` | `-782.2` |
| **`M6`** | **Mixed effects with random slopes** | **`400,151.2`** | **`-6,915.4`** |

Pre-fitted `.rds` models live under `models/` and processed datasets under `data/`. Not suited for extreme-value flood modeling (exponential Gamma tail above ~95th percentile).

## Install

Requires **R 4.5.x** and **Quarto 1.5+**.

```r
renv::restore()
```

## Reproducing

```bash
git clone https://github.com/Chrisolande/semicontinuous-precipitation-glmm.git
cd semicontinuous-precipitation-glmm
quarto render index.qmd
```

`quarto render index.qmd` builds the HTML report in `docs/` directly from the pre-fitted objects in `models/`.

## License

Released under the [MIT License](LICENSE).
