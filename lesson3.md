# More on Numerical integration - 06/03/2024

In this lecture, we face Exercise #3 of lesson 2, specifically the 
computation of cosmological distances and the implementation of a "cosmology" module.

There will also be a Cosmological distance challenge, which will consist of producing 
a file with cosmological distances computed for two different cosmologies.

## Challenge Instructions

You should compute the comoving distances for two cosmologies:

1. $\Lambda CDM$: $H_0 \, = \, 67 \, \mathrm{km} \, \mathrm{s}^{-1} \mathrm{Mpc}^{-1}, \, \Omega_M=0.319, \Omega_r = 0, w=-1$; 
2. $wCDM$: $H_0 \, = \, 67 \,\mathrm{km} \mathrm{s}^{-1} \mathrm{Mpc}^{-1}, \Omega_M=0.319, \Omega_r = 0, w=-1.1$; 

You should compute this at different redshift, from $z_{min}=0$ and $z_{max}=2$, with steps of $\Delta z = 0.01$. 
To create the redshifts, use:

```
z_ref = np.arange(0, 2, 0.01)+0.01/2
```

After computing the comoving distances, save them into a file ("comoving_distances.txt") and store it in Students/YourName/Lesson2/Exercise3/.

If you want to use a header, include it in this way:
```
# z dc_LCDM dc_wCDM
```

Remember to push!

## Slides
[Link to the slides](https://docs.google.com/presentation/d/1EohDZ1Z3UXK0q972bU5mxiryGLFSNoSKw_4zpgzMWxA/edit?usp=sharing)

## Video

