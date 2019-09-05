# Table of contents

**August 2019 continued**

[Aug.28](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug28),
[Aug.29](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug29),
[Aug.30](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug30),


**September 2019**

[Sep.05](https://github.com/kaiiam/phd/wiki/fall_2018_log#sep05),

# Aug.28

Link to [BE529 wiki page](https://wiki.cyverse.org/wiki/display/A2/ACIC+2019+Home)

Graduate advising say's it's not necessary for the PI to be last author on every paper counting toward the thesis. 

# Aug.29

From Matt Bomhoff [script to test if a data package is valid according to FD](https://github.com/hurwitzlab/planet-microbe-scripts/blob/master/scripts/validate_datapackage.py)


# Aug.30

From conversation with Alise about having multiple OBO ontology search hierachies for PM. ATM we have biome (not hierarchically displayed but I'd like to get there), It'd be nice to have ENVO material entity and environmental feature as well, then extend into other such as GO (a search bar for all three hierarchies: mf, cc, bp) and or the NCBI taxon ontology. It would have to be different then just the good old Taara [Ocean Gene Atlas](http://tara-oceans.mio.osupytheas.fr/ocean-gene-atlas/) which enables users to blast search against Tara oceans.

Could get the Interpro terms from the EBI's functional analysis pipeline which gives the the annotation at the read level for example ``SRR1182511.1003639_HWI-EAS165_0077_FC70822AAXX:1:33:12777:2046_1_1_150_-`` SRR1182511 is the accession number and the `-` at the end is the reverse read etc. use interpro2go to get back to the GO terms. It's a little silly because the EBI pipline uses interpro matches with genome coordinants and uses the [interpro2go](https://www.ebi.ac.uk/GOA/InterPro2GO) mapping to get the GO terms. Hence we'd precompute both probably, then when the user uses the GO search bar, it would have to dynamically get the relevant purls (like with all of the search bars) then take those purls, run them against the interpro2go mapping to get the Interpro annotations which match those GO terms. Then it would take that list of terms (for each sample) and go lookup the rows in the table which have those interpro terms, from which it would get the pre-computed abundances as well as the genomic the coordinants then get the DNA sequences. 


Could potentially get the [NCBI taxon ontology](http://www.obofoundry.org/ontology/ncbitaxon.html) purls by running everything with centrifuge which returns NCBI taxon terms such as [9606 homo sapian](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9606), which should be easily matched to the purl with the same ID eg: http://purl.obolibrary.org/obo/NCBITaxon_9606.

Alternatively if we were to use the EBI's taxonomic pipeline which uses silva, we could maybe use this paper about [Analysis of 16S rRNA environmental sequences using MEGAN](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3333176/) which  ``created a mapping file that maps SILVA accession numbers to corresponding NCBI taxonIDs`` it's pretty old, however, 2011 so probably more out of date than centrifuge. 

# Sep.05

[Dynamic reports with knitr R tutorial from jcoliver](https://jcoliver.github.io/learn-r/005-intro-knitr.html)

[OBI issue 1051](https://github.com/obi-ontology/obi/issues/1051) connected to PMO. 