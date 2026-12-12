# Statistical Inference in Gravitational Wave Detection

## Motivation

Inspired by the December 11, 2026 astronomy lecture *Surfing the (Gravitational) Waves!* by Dr. Joseph Lazio, this project uses NANOGrav observations as a practical case study in inferential statistics.

## Research Question

Do pulsar timing observations provide statistical evidence for a gravitational-wave background (GWB), as predicted by general relativity?

## Learning Objective

Understand how statistical inference distinguishes a physical signal from noise using real-world observational data. The goal is to understand and reproduce selected components of the published analysis, not to claim a new astrophysical discovery.

## Scope

- Domain: gravitational-wave astronomy and pulsar timing arrays.
- Core competency: inferential statistics, including hypothesis testing, parameter estimation, uncertainty quantification and model comparison.
- Supporting competencies: time-series analysis, noise modeling and signal processing.
- Study the expected Hellings–Downs spatial correlation and how it differs from models without that correlation.

## Data and References

- [NANOGrav](https://nanograv.org/)
- [The NANOGrav 15-year Data Set: Evidence for a Gravitational-Wave Background](https://arxiv.org/abs/2306.16213) (2023)
- [Official 15-year stochastic analysis tutorials](https://github.com/nanograv/15yr_stochastic_analysis)

The project will use the NANOGrav 15-year dataset or its reduced tutorial version, with the exact release and citation recorded before analysis. Reduced tutorial data may not reproduce published results exactly. Raw files will not be committed without checking size and redistribution terms.

## Methodology

Planned workflow:

1. Understand the physical context: gravitational waves, pulsars, pulsar timing arrays, timing models, residuals and the GWB.
2. Inspect observational files, metadata, timing residuals and measurement uncertainties.
3. Explore temporal structure and noise characteristics; understand why cross-pulsar spatial correlations matter.
4. Formulate competing models: a common low-frequency process without Hellings–Downs correlations versus a process with those correlations, accounting for relevant noise.
5. Study and reproduce selected frequentist analysis components, including a test statistic, an appropriate null distribution and significance assessment. Choose the null-generation method after reviewing the dependence structure and published methodology; naive permutation of time-series observations is not assumed valid.
6. Study Bayesian parameter estimation and model comparison (including Bayes factors) using the official tutorials as a reference, as feasible.
7. Interpret statistical evidence, uncertainty, assumptions and limitations relative to the published study.

## Deliverables

- Reproducible Jupyter notebooks documenting selected analyses.
- A statistical analysis report covering research question, methodology, results, uncertainty and limitations.
- Properly labeled visualizations and references to the original research.

## Results

Pending analysis.

## Limitations

This is an educational, selective reproduction study, not a new detection claim or a commitment to fully replicate the collaboration's analysis. Single-pulsar residuals alone do not establish GWB evidence. Dataset-specific limitations and any deviations from the published methods will be documented.

## Status

Research plan revised; analysis not yet started.
