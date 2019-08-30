# Table of contents

**August 2019 continued**

[Aug.28](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug28),
[Aug.29](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug29),
[Aug.30](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug30),

# Aug.28

Link to [BE529 wiki page](https://wiki.cyverse.org/wiki/display/A2/ACIC+2019+Home)

Graduate advising say's it's not necessary for the PI to be last author on every paper counting toward the thesis. 

# Aug.29

From Matt Bomhoff [script to test if a data package is valid according to FD](https://github.com/hurwitzlab/planet-microbe-scripts/blob/master/scripts/validate_datapackage.py)


# Aug.30

[Ocean Gene Atlas](http://tara-oceans.mio.osupytheas.fr/ocean-gene-atlas/) blast search against Tara oceans.

Could potentially get the [NCBI taxon ontology](http://www.obofoundry.org/ontology/ncbitaxon.html) purls by running everything with centrifuge which returns NCBI taxon terms such as [9606 homo sapian](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9606), which should be easily matched to the purl with the same ID eg: http://purl.obolibrary.org/obo/NCBITaxon_9606.

Alternatively if we were to use the EBI's taxonomic pipeline which uses silva, we could maybe use this paper about [Analysis of 16S rRNA environmental sequences using MEGAN](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3333176/) which  ``created a mapping file that maps SILVA accession numbers to corresponding NCBI taxonIDs`` it's pretty old, however, 2011 so probably more out of date than centrifuge. 