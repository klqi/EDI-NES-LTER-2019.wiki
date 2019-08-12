Welcome to the EDI-NES-LTER-2019 wiki!

The EDI-NES-LTER repository is designed to do IFCB data analyses for automatic and manual classifications. The current scripts and notebooks can be run independently for specific processing that are describe below:

* Namespace Validation
* Geographic Query
* Level 1b File Construction
* Taxon Abundance Analysis
* Biovolume Analysis


To open the jupyter notebooks, it is recommended to use another virtual environment with jupyter and nb_conda_kernels installed, then choose the ifcb-data environment. 

Instructions to create a jupyter environment:

```
conda env create -n jupyter jupyter
conda activate jupyter
conda install nb_conda_kernels
```