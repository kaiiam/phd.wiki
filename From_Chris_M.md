* [Frazil ice issue](https://github.com/EnvironmentOntology/envo/issues/963#issuecomment-639246403) where Chris rants about equivalence classes

> Not necessarily opposed to a shadow, but shadows should be added using a defined DP, using an equivalence axiom with a 1:1 (functional/inverseFunctional) object property, explanation coming in a blog post near you soon....

* COVID KG https://github.com/Knowledge-Graph-Hub/kg-covid-19 

https://douroucouli.wordpress.com/2019/07/11/proposed-strategy-for-semantics-in-rdf-and-property-graphs/
https://douroucouli.wordpress.com/2019/03/14/biological-knowledge-graph-modeling-design-patterns/
https://douroucouli.wordpress.com/category/knowledge-graphs/
https://github.com/cmungall/owlstar
https://kgx.readthedocs.io/

* An Email regarding OBO chemistry:

> Just to be clear, are you using the term 'metaclass' in the sense of a class to which other classes belong, and not in the sense of a super/parent class? 

yes, if I would never use it in the other sense 

Confusing article here but sort of covers it https://en.wikipedia.org/wiki/Metaclass_(Semantic_Web)
 

> For example, in RDF you define a class using: ``:class rdf:type owl:Class .``

Correct, but of course this disappears at the OWL-DL level


* SSSOM

Comments welcome on this proposed standard format for ontology mappings: https://github.com/OBOFoundry/SSSOM

This provides a standard TSV and RDF/OWL rendering for mappings. We also have some incredibly rudimentary python tooling (https://sssom-py.readthedocs.io/) and I would like to have robot support (https://github.com/ontodev/robot/issues/312)

I know mappings are not always a priority for us in OBO, we strive for orthogonality, so no need for "mappings" or equivalence pairs between named classes, when we live entirely in the OBO universe. But mappings are incredibly important for broader adoption of ontologies. We don't do a very good job in OBO of providing accurate, complete mappings with provenance and clear semantics, and this is to our detriment. (as someone partially responsible for "xref" I bear much of the blame here)

Also this is a good opportunity to bring semantic standards and to generalize OBO principles to what is often acknowledged to be one of the most painful and ubiquitous problems in bioinformatics.

* COB units:

https://github.com/OBOFoundry/COB/issues/35

