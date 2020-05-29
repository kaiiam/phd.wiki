# 05.28

`src variables spreadsheet`
electro conductivity

soil ph
soil ec
soil moisture

`Vulnerability and resilience` sheet from src vars:

income level

proportion of population of low income (count and percent)

look at the publication (paper) in `other env qualities` to get some background


TODO: deal with the ACS data first try to get the variables out of that weird spreadsheet.

https://www.census.gov/quickfacts/fact/table/US/PST045219

* The Decennial census data summary data: https://www.census.gov/data/developers/data-sets/decennial-census.html
* Variables for querying: https://api.census.gov/data/2018/acs/acs5/variables.html
* Gitter/Help: https://gitter.im/uscensusbureau/general?source=orgpage#

I think we should use this r package to get the census data https://github.com/walkerke/tidycensus it can do the api call and process the data with tidyverse.


## data folder is in cyverse:

``/iplant/home/rwalls/ua-src-data/ ``


## meeting with Lilliana
for her project need to:

1) odk with chebi import

2) design patterns chemicals in cdno

3) first template chemicals hierarchy from chebi classes build the hierarchy she needs. Create classes liike CDNO glucose derived form amilopectin.

4) dosdp for chemical concentrations using envo concentration classes as roots (eg concentration of calcium in env material).


# 05.29

## Meeting with Chris form CSM (Colorado school of mines)

his chemistry data is in this folder: `/iplant/home/rwalls/ua-src-data/csm/water_chem/data`

in his original MASTER water chem excel sheet there are RA and FA values (unfiltered and filtered) which are in units of mg/l

all values (unless specified) are elemental Fe = elemental iron

for Chris' data the material is freshwater

[tidycensus repo](https://github.com/walkerke/tidycensus)

[owl_patternizer](https://github.com/cmungall/owl_patternizer) from Chris, to find template-able axioms from ontologies, to ingest into templates. Pretty cool. 

[CyVerse Data Store instructions](https://wiki.cyverse.org/wiki/display/DS/Using+iCommands)

get data using irods do iinit with input fields first (I think only first time). 

`iget -K -r /iplant/home/rwalls/ua-src-data/csm/water_chem/data`

get the unique field ID's from the csm data:

```
cut -d "," -f 1 *doc_toc.csv > ../test/doc_toc.txt 
sort -u ../test/doc_toc.txt > ../test/doc_toc_unique.txt

cut -d "," -f 1 *field_data.csv > ../test/field_data.txt 
sort -u ../test/field_data.txt > ../test/field_data_unique.txt

cut -d "," -f 1 *ic.csv > ../test/ic.txt 
sort -u ../test/ic.txt > ../test/ic_unique.txt

cut -d "," -f 1 *icp_aes.csv > ../test/icp_aes.txt 
sort -u ../test/icp_aes.txt > ../test/icp_aes_unique.txt
```