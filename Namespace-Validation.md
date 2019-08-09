# Overview

There are a variety of categories that the IFCB images are classified to, including abiotic and biotic particles. These classifications are done manually (human verification) and automatically (Random Forest algorithm). In order to maintain consistency and obtain taxonomic information, the WoRMS_verify script uses the [Global Names Resolver](https://resolver.globalnames.org/about) (https://resolver.globalnames.org/about) and the [WoRMS database] (http://www.marinespecies.org/index.php) to resolve names and provided/optional Aphia IDs. 

In order to use this script, the R Markdown file can be used to interactively run the file in RStudio or directly run in the command line with the R file. 

The script currently requires an input of a csv file with at least 2 columns with the headers "name" and "international_id". The output is another csv file named "resolved.csv" with more taxonomic information from the provided names and IDs. 