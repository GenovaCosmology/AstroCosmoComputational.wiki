# 1D Numerical integration - 04/03/2024

This lecture will introduce concepts of 1D numerical integration and guide you through the first customization of pyACC. 

## Description

In this set of exercises, you will practice different techniques for 1D numerical integration applied to three scientific cases

- Stellar populations;
- Halo profiles;
- Cosmological distances.
 
## Exercises
This lesson's exercise will focus on the 1D integration of smooth functions.
First, you will create a new module in your pyACC version that implements the method of integration presented.
Then, you will apply the integration routine to three Astro&Cosmo science cases.

### First exercise

- Integrate Salpeter Initial Mass Function to get the following quantities:
  - Total number of stars;
  - Average star mass.
- Plot this number against the slope of the IMF.

### Second exercise

- Integrate Navarro-Frank-White density profile for haloes to get M(<r).
- Plot M(<r) for different combinations of NFW profile parameters.

### Third exercise

- Write, in pyACC, a Python submodule to compute all kinds of cosmological distances. 
  A class is even better.
- Plot cosmological distances using your favorite cosmological model (suggested: Planck18).

### BONUS exercise

- Starting from exercise #3, compute the distance modulus for Planck18 cosmologies. 
- Overplot the luminosity distances measured from Pantheon+ dataset.

## Slides

[Link to slides](https://docs.google.com/presentation/d/1se_wd5ACNmsHxUMk4E2yfPuxP-xlpfGm48TpLkhIZY0/edit#slide=id.g2becdb0197e_0_62)

## Video

## Resources

[Basics of fixed-point quadrature](https://math.libretexts.org/Courses/Mount_Royal_University/MATH_2200%3A_Calculus_for_Scientists_II/2%3A_Techniques_of_Integration/2.5%3A_Numerical_Integration_-_Midpoint%2C_Trapezoid%2C_Simpson's_rule)

[NED calculator - for cosmological calculations](https://astro.ucla.edu/~wright/CosmoCalc.html)

[Link to Pantheon+ resources](https://github.com/PantheonPlusSH0ES/PantheonPlusSH0ES.github.io)

[Distance measures in cosmology - Hogg 1999](https://arxiv.org/abs/astro-ph/9905116)

[Planck 2018 results](https://arxiv.org/abs/1807.06209)