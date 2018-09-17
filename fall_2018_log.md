# Table of contents

**August 2018**

[Aug.19](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug19),
[Aug.21](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug21),
[Aug.22](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug22),
[Aug.23](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug23),
[Aug.31](https://github.com/kaiiam/phd/wiki/fall_2018_log#aug31),

**September 2018**

[Sep.10](https://github.com/kaiiam/phd/wiki/fall_2018_log#sep10),
[Sep.13](https://github.com/kaiiam/phd/wiki/fall_2018_log#sep13),
[Sep.17](https://github.com/kaiiam/phd/wiki/fall_2018_log#sep17),

# Aug.19

meeting with PLB

## ENA biomes

align EBI ENA biome terms to ENVO biomes. Pier had been asked to do this by ENA people, this would provide semantic refference to the large and unprocessed ENA genomic dataholdings which would be made accessable to the planet microbe tools. It could also be used later on as a rich source of material to do machiene learning over. bonnie says yes  

## CAMI

Could dockerize [CAMI](https://data.cami-challenge.org/) and get it to run on our infrustructure.

## Data

Don't waste to much time getting the data cleaned up if CAMERA is too bad, I think it'd be better to leave it be and restart clean. Perhaps get some undergrad interns to help with the annotation task if necessary. My thoughts would be to just make sure that the HOT, TARA, OSD, BAT ... + a couple more standard datasets of interest ...  are ontologized and integrated.

## OWL

pier suggests I read up on the expressivity of owl to better understand what it can represent. I guess to better search ontology knolwedge graphs.

## Discover environments

Use data holdings to machine learn over create new putative environment classifications. Create new envo nodes which may be new unknown environments. Use stats over lots of genomes see if there are reccurent patterns which are not explained by/cluster into known environments, but are perhaps uncaracterized micronieches or something of the sort (uncharacterized envrionments in a human term).

## Observatory data

Observatories to potentially draw data in from: National Ecological Observatory Network [(NEON)](https://www.neonscience.org/), [ARGO](http://www.argo.ucsd.edu/), have a feature in planetmicrobe where we could connect genomic data to sensor data, ask is there any sensor data that is in the same spatiotemporal pocket as this genomic sampling of interest.

## Glomacon

Initative Pier is involved in, following building after 2018 ISME. Omics observatory network. A new MIxS field was made for observatory ID, in an ontology to link. Help to cross compare observatory omics data. Justifies an ecological foundation to doing machine learning on omics data. For example compare the same ecosystem across space or time by having standardized the using the same techniques to do the analysis on. Run a pipline in 2019 and be able to rerun the same thing in 2029 to cross compare potential changes due to global warming. Pier will add me to the google group.

[Bremen 2018 meeting notes](https://www.atlantos-h2020.eu/events/workshop-on-enhancing-omics-observation/)



# Aug.21

## Meeting Bonnie, ALyse

C-DEBI deep dark ocean samples hydrothermal vent, sludge different environments.

bring together HOT, bermuda (BAT), C-DEBI (usc), C-MORE, BCODMO (woods hole) housing cruise/phsiochem ocean chem datasets)

bring in other Earthcube datasets geological ocean chem,


ontologize the metadata

MM-ETSP only in imicrobe  **look this up**

help Matt B to add ontology to his submission tool.

ontology for the informatics tools


## meeting blue-genes, with everyone

restructure schema for our data backend.

[D2L portal for courses](https://d2l.arizona.edu/d2l/loginh/)


# Aug.22 

Pier added me to the [Global Omics Observatory Network (GLOMICON)](https://www.atlantos-h2020.eu/events/workshop-on-enhancing-omics-observation/)

A group for discussions around the Global Omics Observatory Network (GLOMICON).Workshop on enhancing interoperability & coordination of long-term omics observations (Bremen, 21.-23. Feb. 2018)

Pier also sent me the list of EBI biomes, seems pretty reasonable only 491, and I'm sure most are in ENVO.

[Mandatory TA training for my RAship](https://mx.technolutions.net/mpss/c/BAE/jM0HAA/t.2k1/Ouqz496FRZKw6xKcS377NQ/h3/LwgEZ0C4WJ6WP1tBi0-2FXqONUjINtBaiMD3ifDXBZf-2F86GZwWYdwc988EOBkVMbG4xd2YWOPnfh3wbMDowl55aQ-3D-3D)

Bonnie sent me a link to the lab [basecamp page](https://3.basecamp.com/3861925/)


Question for Pier, I presume these will be Biome classes I am to be creating for ENA ebi?s


## meeting blue-genes2

integrate with pegasus /other cyberinf projects.

A collab lady was doing NLP ontology for abstracts

My job harmonize the metadata with EBI.

Checked out metadata for various projects, available in the folder [metadata_planet_microbe_projects](https://github.com/kaiiam/phd/tree/master/projects/metadata_planet_microbe_projects)

I was checking the accession numbers which are provided in the Tara pangaea metadata page. The accession numbers weren't simply search-able in their search bar, hence perhaps there is more to accessing them. So I checked out their page on [Downloading read and analysis data](https://www.ebi.ac.uk/ena/browse/read-download)

try:

```
ftp://ftp.sra.ebi.ac.uk/vol1/<submission accession prefix>/<submission accession>

where <submission accession prefix> contains the first 6 letters and numbers of the SRA Submission accession.
```

trying it with the first tara accession: *ERS1313951* 

ftp://ftp.sra.ebi.ac.uk/vol1/ERS131/ERS1313951

Didn't work perhaps I need permission or something to traverse the file structure. 


# Aug.23

From the Fierer-et-al.-2007-total-microbial-diversity1 paper I was thinking is it possible to do richness and evenness comparisions of functional genes not just OTUs? Could we ask a question of our future large dataholdings such as "what are the richness and evenness of ... some defined set of housekeeping or common functional genes ... across different environment types. Has this been done? Something to think about. Maybe also the richness and evenness of the "hypothetical environment classes" I'd try to discover via machine learning. Could we get a better view of the global richness of these environments? or has this maybe already been done. 

Could we somehow Seperate out bacterial and viral genomic material from the metagenomes? 

# Aug.31

From Alyse [link to her spreadsheet for cleaning the CAMERA metadata](https://lite.framacalc.org/attributes_cleaning)

# Sep.10

Previously get Dr. Clayton T. Morrison to agree to be on my committee. Have a first draft of the ENA ontology project sketched out, will include shortly. 

Met John H. Hartman and Illyoung Choi, collaborators of ours, they suggested to read the [HULK paper](https://www.biorxiv.org/content/early/2018/09/04/408070) like MASH for kmer hashing. Perhaps they can help with the ENA ontology project. This paper makes use of the [CAMI (Critical Assessment of Metagenome Interpretation)](https://www.psc.edu/bridges/user-guide/data-collections) dataset which Pier had suggested we incorporate into imicrobe. 

# Sep.13

I'm presenting for the Sep 27th lab meeting. 

There is major interest in adopting interest in adopting [schema.org](http://schema.org/) across EarthCube, ESIP, RDA and the data facilities across NSF, NOAA and NASA. From Elisha. 

Can print out my health insurance in 5-7 business days from https://www.aetnastudenthealth.com/


# Sep.17

Marine Microbial Eukaryote Transcriptome Sequencing Project (MMETSP) Project is as name implies about transcriptomes of euk phytoplantkon. Phylogeny semantics could be an interesting addition later, set it up to ask questions like, what metabolic processes differentiate Prasinophyceae from Bacillariophyceae, that sort of thing, using the NCBITaxon ontology terms. This is a cool idea for later perhaps.  