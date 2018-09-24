Wiki Page for the management and creation of new OBO ontology terms by which to annotate planet microbe metadata, as well as aid to standardize the commonly used metadata for the marine microbiology & oceanography communities. 

# First Round of Terms to Create:


# PATO:

### salinity
```
An osmolarity quality inhering in a bearer by virtue of the bearer's amount of solute, composed primarily of dissolved ionic compounds, per liter of solution.
```
``is a osmolarity``

[dbxref1](https://en.wikipedia.org/wiki/Salt_(chemistry)), [dbxref2](https://en.wikipedia.org/wiki/Salinity),


### alkalinity

# ENVO:

### alkalinity of water

### alkalinity of seawater

### concentration of bacteria in seawater

[Bacteria](http://purl.obolibrary.org/obo/NCBITaxon_2)

### concentration of prochlorococcus in seawater

[Prochlorococcus](http://purl.obolibrary.org/obo/NCBITaxon_1218)

### concentration of synechococcus in seawater

[Synechococcus](http://purl.obolibrary.org/obo/NCBITaxon_1129)

### salinity of water

### salinity of seawater
```
A salinity quality inhering in seawater by virtue of that seawater's amount of salt content per volume.
```
[salinity](no purl yet) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (['salt'](http://purl.obolibrary.org/obo/CHEBI_24866) and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some ['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149)))) 


### concentration of nitrate and nitrite in seawater

//synonym NOX


## CLASSES to AUTOGENERATE:

### acidity of water
[acidity](http://purl.obolibrary.org/obo/PATO_0001842) 
[water](http://purl.obolibrary.org/obo/ENVO_00002006)

//make it do it like: [acidity of soil](http://purl.obolibrary.org/obo/ENVO_09200010)

### acidity of seawater
['acidity'](http://purl.obolibrary.org/obo/PATO_0001842) 
['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149)

**concentration of** classes

['concentration of'](http://purl.obolibrary.org/obo/PATO_0000033) and (['inheres in'](http://purl.obolibrary.org/obo/RO_0000052) some (X and (['part of'](http://purl.obolibrary.org/obo/BFO_0000050) some Y))) 

### concentration of ammonium in water
//doesn't show up in our data sets but we'll create it to be thorough  
['ammonium'](http://purl.obolibrary.org/obo/CHEBI_28938)
['water'](http://purl.obolibrary.org/obo/ENVO_00002006)


### concentration of ammonium in seawater
['ammonium'](http://purl.obolibrary.org/obo/CHEBI_28938)
['sea water'](http://purl.obolibrary.org/obo/ENVO_00002149)

### concentration of chlorophyll a in water

### concentration of chlorophyll a in seawater

### concentration of chlorophyll b in seawater

### concentration of nitrate in water

### concentration of nitrate in seawater

### concentration of nitrite in water

### concentration of nitrite in seawater

### concentration of nitrous oxide in seawater

### concentration of oxygen in water 
// get axiom purls from my msc datastore

### concentration of oxygen in seawater 

### concentration of phosphate in water

### concentration of phosphate in seawater

### concentration of silicate in water

### concentration of silicate in seawater


### conductivity of water 

//use the template from the purl: http://purl.obolibrary.org/obo/ENVO_09200016 conductivity of soil

### conductivity of seawater


### depth of water

### depth of seawater


### fluorescence of seawater
//use this purl for fluorescence http://purl.obolibrary.org/obo/PATO_0000018 and structure the term similarly to conductivity of soil http://purl.obolibrary.org/obo/ENVO_09200016

### pressure of water
//no example in our set but could be useful later

### pressure of seawater

### temperature of seawater
