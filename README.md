# Constrained-based modelling in Python applied to plant systems

This repository contains a collections notebooks of Jupyter notebooks prepared
for the [GCB 2023](https://gcb2023.de/) (German Conference on Bioinformatics)
workshop.

To ensure a consistent environment, we recommend using conda to set up the
required environment using the provided `environment.yml` file.

## Installation and Environment Setup

### Using Conda

1. **Install Conda:** If you don't have Conda installed, follow the installation
   instructions
   [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html).
   A faster alternative to conda is the reimplementation
   [mamba](https://mamba.readthedocs.io/en/latest/installation.html) or
   micromamba.

2. **Clone the Repository:** Clone this repository to your local machine.

   ```
   git clone git@github.com:Toepfer-Lab/workshop_gcb23.git
   cd workshop_gcb23
   ```

3. **Create Conda Environment:** Open a terminal or command prompt and navigate
   to the repository folder. Then, use the following command to create a Conda
   environment based on the `environment.yml` file. The name of the environment
   will be `gcb2023`

   ```
   conda env create -f environment.yml
   ```

4. **Activate Environment:** Activate the newly created Conda environment.

     ```
     conda activate gcb2023
     ```

5. **Launch Jupyter:** Run the notebooks using the command prompt.

     ```
     jupyter notebook 
     ```

### Alternative: Running via Binder

You can also run the code in this repository without installing anything
locally. Click the following Binder link to launch the code in an interactive
environment:

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Toepfer-Lab/workshop_gcb23/main?filepath=toc.ipynb)

Clicking the badge or link will open the repository in Binder, which will create
a virtual environment for you to interact with the code.

---

Written by:

Tiago Moreira Machado  
Stefano Camborda La Cruz  
Prof. Dr. Nadine Töpfer
