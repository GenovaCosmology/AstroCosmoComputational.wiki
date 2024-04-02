# Sampling techniques - 28/03/2024

In this lecture we will discuss different techniques to extract 
samples from PDFs

## Description

- 1D sampling
- Cholesky decomposition
- Rejection sampling 
- Monte Carlo Markov Chain 
  - basics
  - popular algorithms
  - Chain analysis

## Exercises

### First exercises

- Sample a 2D distribution using rejection sampling
- Implement rejection sampling algorithm in pyACC
- Estimate relevant quantities from samples
 
### Second exercise

- Sample a 2D distribution using Metropolis-Hastings algorithm
- Implement MH sampling algorithm in pyACC
- Estimate relevant quantities from samples + plots

### Third exercise

- Use MCMC to extract posterior of cosmological parameters obtained from SNIa data.
- Characterize your PDF for different cosmological models
- Plot contours
- Compute relevant quantities
- Store your chain! We will compare them!


## Slides

[Link to slides](https://docs.google.com/presentation/d/1FRoGaNdagz4xPJuVq_KlLlzWgDBU2FJfEh0NRbSy49s/edit?usp=sharing)

## Video

## Resources

[Interactive MCMC](https://chi-feng.github.io/mcmc-demo/app.html)

### Popular MCMC packages

[emcee](https://emcee.readthedocs.io/en/stable/)
[MultiNest](https://github.com/JohannesBuchner/MultiNest)
[UltraNest](https://johannesbuchner.github.io/UltraNest/index.html)
[PolyChord](https://cobaya.readthedocs.io/en/latest/sampler_polychord.html)
[Dynesty](https://dynesty.readthedocs.io/en/stable/)

### Chain visualizers

[corner](https://corner.readthedocs.io/en/latest/)
[GetDist](https://getdist.readthedocs.io/en/latest/)
[ChainConsumer](https://samreay.github.io/ChainConsumer/)


