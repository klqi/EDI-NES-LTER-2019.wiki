Several data repositories ([EDI](https://environmentaldatainitiative.org/), [NASA SeaBASS](https://seabass.gsfc.nasa.gov/)…) require the submission of a lower level dataset derived from the raw data. The format of the IFCB level 1b file currently includes the headers: “permalink”, “namespace_automated”, “identification_automated”, “namespace_manual”, “identification_manual”, “worms_higher_order_manual”, “higher_order_id”, “Area”, “Biovolume”, “MajorAxisLength”, and “MinorAxisLength”. This current structure maintains the separation of individual regions of interest (ROIs) and their corresponding data and features. 

To run the level 1b construction script, enter the auto_join directory and run the “auto_extract.py” script. 

```
cd auto_join
python auto_extract.py
```

A GUI will pop up, prompting the input of a csv file with all the manual samples to analyze. Select a file that at least contains column headers named: “pid", "class_name", "roi", "user_id", and “verifications”. 

The script will run the WoRMS_verify script if existing resolved files for automatic and manual classifications do not exist. A progress bar indicating the level of completion will print once files from the IFCB dashboard start merging with the taxonomic data. 

There are 4 generated output files. 
* level_1b.csv- the complete level 1b file with the above mentioned columns
* resolved_manual.csv- output from the WoRMS_verify script on manual classifications
* resolved_auto.csv- output from the WoRMS_verify script on automatic classifications
* intermediate_names_ids.csv- an intermediate file used as input for the WoRMS_verify script
