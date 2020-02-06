
# Overview # 

This repo is used to curate gridded datasets used in support of the PMP and E3SM diagnostics and other CMEC related activities.  It is tightly aligned with the obs4MIPs data specifications and therefore the most CMIP data structures (i.e., CMIP6).  A simplified overview of the process to add new data is as follows:  1) download the data needed and 2) develop a CMOR3 python script to process the data.  
   
***

## Adding new data

At LLNL, desired datasets are added by one of the team members (with permissions) helping to curate PCMDIobs to the following location: /p/user_pub/pmp/pmp_obs_preparation/orig/data.  Here, the contributor creates a new directory with a name that reasonably identifies the dataset.  In that directory, they include all of the data they have downloaded along with a README.txt file with the following information:  1) The URL where the dataset was retrieved, 2) the date it was downloaded, and 3) the initials of the person who retrieved the data.

## Using CMOR to prepare the data

### Installing CMOR3 required utilities










