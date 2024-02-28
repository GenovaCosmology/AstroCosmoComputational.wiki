# Introduction & setup - 28/02/2024

This introductory lecture will set the stage for the course.

## Description

- Course presentation
  - Program
  - Structure of the lectures
  - Practice and exercises
  - Exam 
- Coding practices
  - Python
  - Anaconda / environments
  - Visual Studio Code
  - Git
 
## Exercises

### First exercises

- Create a branch from the official repository.
- Add a folder with your name.
- Push to branch and ask for merge request (TBD).

### Second exercise

- Install Anaconda.
- Create an environment with the `environment.yml´ file.

### Third exercise

- Create a Python module which implements a customised logger (AKA print alternative, see example).
- Add docstring documentation.
- Push to your branch and ask for merge request.

### BONUS exercises

Add (local) Sphinx documentation to your module.

## Slides

[Link to slides](https://docs.google.com/presentation/d/15DRj6lr7uf7VRkfoaP0apv_Jhm30CDv1haJrl2ArKoE/edit?usp=sharing)

## Video

## Tips

Switch to mamba solver (to speed up conda stuff)

## prioritize 'conda-forge' channel
conda config --add channels conda-forge

## update existing packages to use 'conda-forge' channel
conda update -n base --all

## install 'mamba'
conda install -n base mamba

