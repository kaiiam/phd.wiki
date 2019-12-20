Wiki page for the work on the Planet Microbe project.

[Link to basecamp folder](https://3.basecamp.com/3861925/projects/5190807)

[Link to google docs](https://docs.google.com/spreadsheets/d/1Ku7x8fudmX_bhv7dBgZuhFpHdHjH73Vg6ZjQWMP-j9A/edit#gid=1749738721) mapping metadata from the projects to ontology terms.

Link to draft of [Planet Microbe paper](https://docs.google.com/document/d/1XT0hvUpDI7pThXX8C1xJqWD09AvBdYZOcqJjXKCD3Mg/edit)

# Planet_microbe_ontology_terms

Wiki Page for the management and creation of new OBO ontology terms by which to annotate planet microbe metadata, as well as aid to standardize the commonly used metadata for the marine microbiology & oceanography communities. 

Created google spread sheet for the [Automated term creation](https://docs.google.com/spreadsheets/d/1ho9Q8JCHEOFPqNDBYMzY4jebwNa6CkHLzYmvMRy4iCY/edit#gid=0)


# Terms to Create:

## Manual term creation

# PATO:

### alkalinity

### turbidity
//subclass of ['opacity'](http://purl.obolibrary.org/obo/PATO_0000957)

### salinity
```
An osmolarity quality inhering in a bearer by virtue of the bearer's amount of solute, composed primarily of dissolved ionic compounds, per liter of solution.
```
``is a osmolarity``

[dbxref1](https://en.wikipedia.org/wiki/Salt_(chemistry)), [dbxref2](https://en.wikipedia.org/wiki/Salinity),


# ENVO:

## Manual term creation

### concentration of nitrate and nitrite in water
//synonym NOX
['nitrate'](http://purl.obolibrary.org/obo/CHEBI_17632)
['nitrite'](http://purl.obolibrary.org/obo/CHEBI_16301)
['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149)

### alkalinity of water
['alkalinity'](no purl yet)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### salinity of water
```
A salinity quality inhering in water by virtue of that water's amount of salt content per volume.
```
[salinity](no purl yet) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['salt'](http://purl.obolibrary.org/obo/CHEBI_24866) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['water'](http://purl.obolibrary.org/obo/ENVO_00002006)))) 

### turbidity of water
['turbidity'](no purl yet)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of bacteria in water
This may refer to any microorganism not just bacteria perhaps just prokaryotes but maybe also small eukaryotes double check this. 
['Bacteria'](http://purl.obolibrary.org/obo/NCBITaxon_2)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)


## Automated term creation

**entity_attribute_location design pattern**

Making use of the pattern from the design pattern script [entity_attribute_location.yaml](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/patterns/entity_attribute_location.yaml) and data csv [entity_attribute_location.csv](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/modules/entity_attribute_location.csv)

**concentration of** classes

['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (X and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some Y))) 

### concentration of ammonium in water
['ammonium'](http://purl.obolibrary.org/obo/CHEBI_28938)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of chlorophyll a in water
['chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_18230)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of chlorophyll b in water
['chlorophyll b'](http://purl.obolibrary.org/obo/CHEBI_27888)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of chlorophyllide a in water
['chlorophyllide a'](http://purl.obolibrary.org/obo/CHEBI_16900)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of bacteriochlorophyll a in water
['bacteriochlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_30033)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of alloxanthine in water 
['alloxanthine'](http://purl.obolibrary.org/obo/CHEBI_28315)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of peridinin in water 
['peridinin'](http://purl.obolibrary.org/obo/CHEBI_44882)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of carotene in water  
['carotene'](http://purl.obolibrary.org/obo/CHEBI_23042)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of alpha-carotene in water  
['alpha-carotene'](http://purl.obolibrary.org/obo/CHEBI_28425)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of beta-carotene in water  
['beta-carotene'](http://purl.obolibrary.org/obo/CHEBI_17579)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of divinyl chlorophyll a in water  
['divinyl chlorophyll a'](http://purl.obolibrary.org/obo/CHEBI_73113)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of divinyl chlorophyll b in water
['divinyl chlorophyll b'](http://purl.obolibrary.org/obo/CHEBI_73115)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of neoxanthin in water  
['neoxanthin'](http://purl.obolibrary.org/obo/CHEBI_25501)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of fucoxanthin in water
['fucoxanthin'](http://purl.obolibrary.org/obo/CHEBI_5186)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of adenosine triphosphate in water
['Adenosine 5'-triphosphate'](http://purl.obolibrary.org/obo/CHEBI_15422)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of guanosine triphosphate in water
['Guanosine 5'-triphosphate'](http://purl.obolibrary.org/obo/CHEBI_15996)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of hydrogen peroxide in water
['hydrogen peroxide'](http://purl.obolibrary.org/obo/CHEBI_16240)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of hydrogen sulfide in water
['hydrogen sulfide'](http://purl.obolibrary.org/obo/CHEBI_16136)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of methane in water
['methane'](http://purl.obolibrary.org/obo/CHEBI_16183)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of lutein in water
['lutein'](http://purl.obolibrary.org/obo/CHEBI_28838)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of violaxanthin in water
['violaxanthin'](http://purl.obolibrary.org/obo/CHEBI_27295)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of zeaxanthin in water
['zeaxanthin'](http://purl.obolibrary.org/obo/CHEBI_27547)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of nitrate in water
['nitrate'](http://purl.obolibrary.org/obo/CHEBI_17632)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of nitrite in water
['nitrite'](http://purl.obolibrary.org/obo/CHEBI_16301)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of nitrous oxide in water
['nitrous oxide'](http://purl.obolibrary.org/obo/CHEBI_17045)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of oxygen in water 
['dioxygen'](http://purl.obolibrary.org/obo/CHEBI_15379)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of phosphate in water
['phosphate'](http://purl.obolibrary.org/obo/CHEBI_26020)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of prochlorococcus in water
['Prochlorococcus'](http://purl.obolibrary.org/obo/NCBITaxon_1218)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of silicate in water
['silicate(4-)'](http://purl.obolibrary.org/obo/CHEBI_29241)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of synechococcus in water
['Synechococcus'](http://purl.obolibrary.org/obo/NCBITaxon_1129)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

**additional terms not in the original datasets but which may show up in oceanography/microbial ecology measurements: 

### concentration of nitric oxide in water
[nitric oxide](http://purl.obolibrary.org/obo/CHEBI_16480)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of sulfate in water
[sulfate](http://purl.obolibrary.org/obo/CHEBI_16189)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of hydrogen sulfide in water
[hydrogen sulfide](http://purl.obolibrary.org/obo/CHEBI_16136)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### concentration of methane in water
[methane](http://purl.obolibrary.org/obo/CHEBI_16183)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

**add iron and manganese next**

**entity_attribute design pattern**

The following use the [entity_attribute.yaml](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/patterns/entity_attribute.yaml) design pattern, with [entity_attribute.csv](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/modules/entity_attribute.csv) data csv. Which was responsible for the creation of the example class [acidity of soil](http://purl.obolibrary.org/obo/ENVO_09200010) or [conductivity of soil](http://purl.obolibrary.org/obo/ENVO_09200016). 

### acidity of water
['acidity'](http://purl.obolibrary.org/obo/PATO_0001842) 
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### conductivity of water 
['conductivity'](http://purl.obolibrary.org/obo/PATO_0001585)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### depth of water
['depth'](http://purl.obolibrary.org/obo/PATO_0001595)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### fluorescence of water
['fluorescence'](http://purl.obolibrary.org/obo/PATO_0000018)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)

### pressure of water
['pressure'](http://purl.obolibrary.org/obo/PATO_0001025)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)


