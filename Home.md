Welcome to the EDI-NES-LTER-2019 wiki!

The EDI-NES-LTER repository is designed to do IFCB data analyses for automatic and manual classifications. The current scripts and notebooks can be run independently for specific processing that are describe below:

* [Namespace Validation](https://github.com/klqi/EDI-NES-LTER-2019/wiki/Namespace-Validation)
* [Geographic Query](https://github.com/klqi/EDI-NES-LTER-2019/wiki/Geographic-Query)
* [Level 1b File Construction](https://github.com/klqi/EDI-NES-LTER-2019/wiki/File-1b-Construction)
* [Taxon Abundance Analysis](https://github.com/klqi/EDI-NES-LTER-2019/wiki/Taxon-Abundance-Analysis)
* [Biovolume Analysis](https://github.com/klqi/EDI-NES-LTER-2019/wiki/Biovolume-Analysis)


To open the jupyter notebooks, it is recommended to use another virtual environment with jupyter and nb_conda_kernels installed, then choose the ifcb-data environment. 

Instructions to create a jupyter environment:

```
conda env create -n jupyter jupyter
conda activate jupyter
conda install nb_conda_kernels
```