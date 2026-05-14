# sobirturaev72_Nonparametric-GC-Kinematic-Atlas
MATLAB pipeline for a reliability-tested, non-parametric atlas of projected velocity-dispersion profile transitions in Milky Way globular clusters, including changepoint diagnostics, bootstrap/jackknife validation, source-family tests, and synthetic recovery experiments.
# Non-Parametric Kinematic Atlas of Globular Cluster Velocity-Dispersion Transitions

This repository contains the MATLAB analysis pipeline developed for a reliability-tested, non-parametric atlas of projected velocity-dispersion profile transitions in Milky Way globular clusters.

The code accompanies the manuscript:

> **[Insert final manuscript title here]**  
> Q. Yuldoshev et al.  
> Submitted to *Monthly Notices of the Royal Astronomical Society*.

The pipeline analyses binned projected velocity-dispersion profiles, identifies statistically supported radial kinematic transitions, and evaluates their robustness through a multi-layer validation framework.

---

## Scientific purpose

Globular cluster velocity-dispersion profiles often show radial changes in shape that may encode information about internal dynamical structure, outer-halo behaviour, source-family systematics, or the transition between different kinematic regimes.

This repository provides a reproducible framework to:

- compare single-slope and broken-slope descriptions of velocity-dispersion profiles;
- identify candidate transition radii;
- quantify inner and outer logarithmic slope contrasts;
- estimate kinematic transition significance;
- evaluate whether apparent transitions are statistically and methodologically reliable;
- construct a quality-controlled atlas of globular-cluster kinematic profile behaviour.

The framework is empirical and diagnostic. It is not intended to replace full Jeans, multimass distribution-function, or direct \(N\)-body modelling.

---

## Main analysis products

The pipeline computes the following primary non-parametric diagnostics:

- \(R_{\rm cp}\): preferred changepoint radius;
- \(R_{\rm cp}/r_h\): transition radius in half-light-radius units;
- \(R_{\rm cp}/r_c\): transition radius in core-radius units;
- \(\gamma_{\rm single}\): global single-slope index;
- \(\gamma_{\rm in}\): inner radial logarithmic slope;
- \(\gamma_{\rm out}\): outer radial logarithmic slope;
- \(\Delta\gamma = \gamma_{\rm out}-\gamma_{\rm in}\): slope-transition amplitude;
- \(|\Delta\gamma|\): absolute transition strength;
- \(\Delta{\rm BIC}\): Bayesian Information Criterion preference for broken versus single slope;
- KTS: kinematic transition significance;
- \(\log{\rm KCI}\): fixed-scale integrated kinematic concentration index;
- empirical reliability class.

---

## Reliability framework

A central feature of the code is that transition classification is not based on \(\Delta{\rm BIC}\) alone.

The pipeline combines formal changepoint statistics with:

- parametric-bootstrap uncertainty propagation;
- jackknife bin-removal sensitivity;
- smoothing stability tests;
- source-family consistency checks;
- outer-bin leverage tests;
- synthetic smooth-profile false-positive experiments;
- injected-break recovery tests.

These diagnostics are used to distinguish:

- **robust transitions**;
- **probable transitions**;
- **tentative or cautionary cases**;
- **BIC-only or inconclusive systems**.

---

## Sample logic used in the manuscript

The manuscript workflow is:

1. Parent compilation:
   - 156 Milky Way globular cluster projected velocity-dispersion profiles.

2. Diagnostic-audit sample:
   - 48 clusters with complete non-parametric diagnostic outputs.

3. Final quality-controlled interpretation sample:
   - 38 clusters retained after reliability filtering;
   - 9 robust transitions;
   - 29 probable transitions.

4. Cautionary systems:
   - 10 systems retained in the diagnostic audit but excluded from the principal population-level interpretation.

---

## Input data format

The code uses binned projected velocity-dispersion profiles. A typical velocity-dispersion table contains:

| Column | Meaning |
|---|---|
| `R_arcsec` | Projected radius in arcsec |
| `NStar` | Number of stars in the bin, when available |
| `sigma_kms` | Velocity dispersion in km s\(^{-1}\) |
| `err_up_kms` | Upper uncertainty |
| `err_low_kms` | Lower uncertainty |
| `TypeCode` | Source-family identifier |

Surface-brightness profiles and structural parameters may also be used in cluster-specific physical follow-up scripts, where applicable.

---

## Kinematic concentration index

The fixed-scale integrated kinematic concentration index is defined as

\[
\log_{10}{\rm KCI}
=
\log_{10}
\left[
\frac{
\int_{R_{\min}}^{0.5r_h} \sigma^2(R)\,dR
}{
\int_{0.5r_h}^{r_h} \sigma^2(R)\,dR
}
\right].
\]

In the code, the integrals are evaluated numerically using the smoothed/interpolated dispersion profile. The bootstrap uncertainty of \(\log{\rm KCI}\) is also propagated and reported.

This quantity is interpreted as an empirical concentration descriptor of the squared velocity-dispersion profile, not as a direct physical kinetic-energy integral.

---

## Repository structure

A suggested organisation of the repository is:

```text
.
├── README.md
├── LICENSE
├── CITATION.cff
├── src/
│   ├── main_atlas_pipeline.m
│   ├── changepoint_diagnostics.m
│   ├── bootstrap_uncertainty.m
│   ├── jackknife_sensitivity.m
│   ├── smoothing_stability.m
│   ├── source_family_tests.m
│   ├── synthetic_false_positive_tests.m
│   └── helper_functions/
├── cluster_runs/
│   ├── NGC5139/
│   ├── NGC6388/
│   ├── NGC2808/
│   └── ...
├── figures/
│   ├── workflow/
│   ├── atlas_results/
│   └── article_figures/
├── tables/
│   ├── machine_readable_atlas/
│   ├── appendix_tables/
│   └── correlation_outputs/
└── example_outputs/
