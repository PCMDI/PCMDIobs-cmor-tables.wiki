
# Overview # 

This repo is used to curate gridded datasets used in support of the PMP and E3SM diagnostics and other CMEC related activities.  It is tightly aligned with the obs4MIPs data specifications and therefore the organization of CMIP data.  A simple overview of the process to add new data is as follows:  1) download the data needed, 2) develop a CMOR3 python script and input json file, and 3) process the data.

The current version is python 3 compatible and uses CDMS2 to read in the data and re-write it with CMOR3.  All necessary software needed for this process is available via conda:

conda create -n MY_ENV_NAME -c conda-forge cmor cdms2 cdutil python=3.8

   
***

## Adding new data

At LLNL, desired datasets are added by one of the team members (with permissions) helping to curate PCMDIobs to the following location: /p/user_pub/pmp/pmp_obs_preparation/orig/data.  Here, the contributor creates a new directory with a name that reasonably identifies the dataset.  In that directory, they include all of the data they have downloaded along with a README.txt file with the following information:  1) The URL where the dataset was retrieved, 2) the date it was downloaded, and 3) the email address of the person who retrieved and processed the data.  With the contents of the README file adhering the the template below, to further provenance documentation this information will eventually be added to the netCDF files with via the "curation_provenance" attribute.

## Using CMOR to prepare the data

### Installing CMOR3 required utilities










