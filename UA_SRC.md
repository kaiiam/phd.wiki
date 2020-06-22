# Links

[SRC Variables](https://docs.google.com/spreadsheets/d/1i0SuD0C0WkhlTJyicP-LY2ncUF03E1PjSTGQ9UPdZec/edit?ts=5e5d891b#gid=0) 

[SRC-data-supplement drive folder](https://drive.google.com/drive/folders/17IN4Wbd1jDps9hsH51kExynW7PJKXqxX)

[UA-SRC-data](https://github.com/UA-SRC-data)

[SRC Data Suppl. Meeting Notes](https://docs.google.com/document/d/1XH4gQKLf8x_agRSDn08VgTPFqiVPRkf8xqdjNCxfWHk/edit)

[Gardenroots drive folder](https://drive.google.com/drive/folders/1aMC0huZhXwEGGNJtBPMyni840OSCLdxg)

# objectives 

1) Add SRC-relevant concentration classes into ENVO. 

May also have some other medical terms following the same design pattern. 

2) build up the [SRC application ontology](https://github.com/UA-SRC-data/srpdio)  

It will draw other terms from things like the [SDGIO ontology](https://github.com/SDG-InterfaceOntology/sdgio) to add resiliency, vulnerability, number of households with cellphone service, number of households with med insurance etc. see the [Ramirez-IUC-DataScience-attributes spreadsheet](https://docs.google.com/spreadsheets/d/15CLF4Z2y42XjNpiDLPTD7VFdYYOBtoE9DWERDxy18to/edit#gid=680514408) for the terms needed. 

3) Work on BCO add terms there 

Can maybe add some of the BCO relevant PMO terms. Possibly a `measure relating to enumeration of aggregation of organisms` hierarchy maybe with a template pattern? 

4) Work on review manuscript

5) Help with [MIxS RDF](https://github.com/GenomicsStandardsConsortium/mixs-rdf)


# Datasets/projects


## Internal Use Case

* Monica's data:  (Make sure to get links/find it from ken)
  * Garden soil also has metal chemical concentrations. in plants (garden) soil and (?tap) water. [Gardenroots drive folder](https://drive.google.com/drive/folders/1aMC0huZhXwEGGNJtBPMyni840OSCLdxg)
    * Soil
    * Water
    * Plant
    * DUST: Ramona said I can ignore this **@Monica** is that true?
    * TOASK Ken/Monica: Where is this in cyverse or in the drive folder.
    * TODO KAI: make sheets in `SRC Variables`

  * EJ Screen
    * [ejscreen site](https://www.epa.gov/ejscreen)
    * in [SRC Variables](https://docs.google.com/spreadsheets/d/1i0SuD0C0WkhlTJyicP-LY2ncUF03E1PjSTGQ9UPdZec/edit?ts=5e5d891b#gid=0): `Vulnerability and resilience` sheet

  * Census data 
    * ACS data Ken Dorsey and I all agreed to look at it to try and figure out what census vars to get, I'll help Dorsey learn some basic R to try and use the tidycensus package to explore the data.

    * [tidycensus](https://github.com/walkerke/tidycensus), [example](https://walker-data.com/tidycensus/articles/other-datasets.html)
    * [SRC Variables](https://docs.google.com/spreadsheets/d/1i0SuD0C0WkhlTJyicP-LY2ncUF03E1PjSTGQ9UPdZec/edit?ts=5e5d891b#gid=0): `Vulnerability and resilience` sheet
    * Can explore using terms from SDGIO but it doesn't seem to have what we need, would need to add it, I think for sake of time I'll start with adding the terms to srpdio. Ramona's OK TO MAKE IN SRPDIO for now.

  * USGS water data 
    * metal concentrations in water, for Monica separate form the garden roots. (should be same metal in maybe another material) **@Monica** is the correct?
    * TOASK where is the cyverse path, and header info for these? 



* Priyanka's data:
  * Greenhouse Plant data
    * data for plants in mine tailing with/without compost, has bulk tissue samples of plant roots, (vascular) leaves and shoots (ramona to add). for 
  * Greenhouse Soil data
    * has metal concentrations in plain compost might have it in mine tailing/compost.

  * Also has RNA-seq gene expression data might not may it to ontology terms.


## External Use Case

* Colorado School of Mines (CSM) 
  * Chemical concentration data
    * `Cyverse`: `/iplant/home/rwalls/ua-src-data/csm/water_chem/data`
    * [SRC Variables](https://docs.google.com/spreadsheets/d/1i0SuD0C0WkhlTJyicP-LY2ncUF03E1PjSTGQ9UPdZec/edit?ts=5e5d891b#gid=0): `csm_freshwater_chemistry` sheet
  * Benthic Organismal abundance data taxa counts 
    * For now create these taxa classes in SRPDIO with a design pattern using something like `bco taxonomic inventory process` and NCBITaxon purls. If successful could later add it to BCO module. Could use Deign pattern like Pattern similar to http://purl.obolibrary.org/obo/IDOMAL_0000428

