# Summary

Suggestion from Ramona Walls to have OBO ontology for common parameters, measurements and concentrations. 

First use case RDF version of MIxS. 

Launch using the BerkelyBop ontology development kit ['ODK'](https://github.com/INCATools/ontology-development-kit). Would almost exclusively use design patterns, having a variety of yaml patterns similar to the ENVO **chemical_concentration** patterns see example [csv](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/modules/chemical_concentration.csv) and [yaml](https://github.com/EnvironmentOntology/envo/blob/master/src/envo/patterns/chemical_concentration.yaml) files from ENVO. 


## Concentration of x chemical entity in predetermined material patterns:
```concentration of and (inheres in some (X and (part of some ENV_MAT)))```

Where ENV_MAT includes:
- ENVO:[soil](http://purl.obolibrary.org/obo/ENVO_00001998) (for MIxS Soil)
- ENVO:[liquid water](http://purl.obolibrary.org/obo/ENVO_00002006) (for MIxS Water)
- ENVO:[air](http://purl.obolibrary.org/obo/ENVO_00002005) (for MIxS Air)
- ENVO:[sediment](http://purl.obolibrary.org/obo/ENVO_00002007) (for MIxS Sediment)
- ENVO:[sludge](http://purl.obolibrary.org/obo/ENVO_00002044) (for MIxS Wastewater/sludge)
- ENVO:[biofilm](http://purl.obolibrary.org/obo/ENVO_00002034) (for MIxS Microbial mat/biofilm)
- ENVO:[microbial mat](http://purl.obolibrary.org/obo/ENVO_01000008) (for MIxS Microbial mat/biofilm)
- UBERON:[blood](http://purl.obolibrary.org/obo/UBERON_0000178)
- UBERON:[feces](http://purl.obolibrary.org/obo/UBERON_0001988)
- UBERON:[urine](http://purl.obolibrary.org/obo/UBERON_0001088)
- UBERON:[milk](http://purl.obolibrary.org/obo/UBERON_0001913)
- PO:[plant anatomical entity](http://purl.obolibrary.org/obo/PO_0025131) (for MIxS Plant-associated)
- PO:[root](http://purl.obolibrary.org/obo/PO_0009005)
- PO:[leaf](http://purl.obolibrary.org/obo/PO_0025034)
- FOODON:[food product type](http://purl.obolibrary.org/obo/FOODON_03400361)

## physical quality design patterns (all PATO)
```QUALITY and (inheres in some X (environmental material))```

Where QUALITY includes:
- [acidity](http://purl.obolibrary.org/obo/PATO_0001842)
- [depth](http://purl.obolibrary.org/obo/PATO_0001595)
- [electrical conductivity](http://purl.obolibrary.org/obo/PATO_0001757)
- [elevation](http://purl.obolibrary.org/obo/PATO_0001687)
- [fluorescence](http://purl.obolibrary.org/obo/PATO_0000018)
- [height](http://purl.obolibrary.org/obo/PATO_0000119)
- [humidity](http://purl.obolibrary.org/obo/PATO_0015009)
- [luminance](http://purl.obolibrary.org/obo/PATO_0001718)? (in units of lux)
- [mass density](http://purl.obolibrary.org/obo/PATO_0001019)
- [mass](http://purl.obolibrary.org/obo/PATO_0000125)
- [pressure](http://purl.obolibrary.org/obo/PATO_0001025)
- [temperature](http://purl.obolibrary.org/obo/PATO_0000146)
- [texture](http://purl.obolibrary.org/obo/PATO_0000150)
- [alkalinity](missing from PATO)
- [altitude](missing from PATO)
- [reduction potential](missing from PATO)
- [salinity](missing from PATO)
...

Current examples: [temperature of soil](http://purl.obolibrary.org/obo/ENVO_09200012), [temperature of water](http://purl.obolibrary.org/obo/ENVO_09200014), [pressure of water](http://purl.obolibrary.org/obo/ENVO_3100033), [humidity of soil](http://purl.obolibrary.org/obo/ENVO_09200015), [acidity of soil](http://purl.obolibrary.org/obo/ENVO_09200010), [fluorescence of water](http://purl.obolibrary.org/obo/ENVO_3100032)


### rates?

For example: MIxS `aminopeptidase activity` could use GO:[aminopeptidase activity](http://purl.obolibrary.org/obo/GO_0004177) PATO:[rate](http://purl.obolibrary.org/obo/PATO_0000161)

### ratio?

For example: MIxS `carbon/nitrogen ratio` could use PATO:[proportionality to](http://purl.obolibrary.org/obo/PATO_0001470) some (carbon atom and nitrogen atom)


### flux?

For example: MIxS `photon flux` could use PATO:[flux](http://purl.obolibrary.org/obo/PATO_0001030) and [photon](http://purl.obolibrary.org/obo/CHEBI_30212)


## Ontology Imports
- PATO
- ENVO
- UBERON
- PO