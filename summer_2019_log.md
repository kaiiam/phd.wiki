# Table of contents

**May 2019**

[may.28](https://github.com/kaiiam/phd/wiki/summer_2019_log#may28),



# may.28

Have previously been working on the EBI/JGI GOLD microbiome terms, see [my Tax-E page](https://github.com/kaiiam/phd/wiki/Tax-E#issues).

I was going through the [JGI GOLD](https://gold.jgi.doe.gov/distribution) (see ``Biosample Ecosystem Classification`` and ``Ecosystem Tree``), many of the publicly shown microbiome samples are publicly availible in NCBI and you can follow the links through the JGI pages to get to the SRX numbers. Hence I think it may actually be possible (perhaps a better way like an API also exists) to grab all (or most of) that JGI microbiome data in addition to the EBI data. Especially once I've added JGI paths to the microbiome terms, as I have done with the EBI path URLs. Taken together, I could harness both the EBI and JGI metagenome dataholdings in the kmer based retrieval problem to predict/suggest a new sample's microbiome annotation term. Bonnie and I had previously discussed this, however now that I have a better feel for the JGI dataholdings, which are larger than those at EBI MGNIFY, I think we could really pull this off. It's leveraging the best of both worlds Pier and Chris' defacto life science/omics data annotation ontology, and the Hurwitz lab's kmer analytics. 

Need to look into using MGNIFY's API, as well as if JGI has an API otherwise how to webcrawl through their pages to get SRX numbers, then use a tool like Matt or perhaps from NCBI's API has to pull the metagenomic data to an HPC. Use a tool like simka make kmer profiles and classify them, and suggest nearest neighbors, filter those through the ENVO microbiome hierarchy and return/suggest the lowest common ancestor node. It would be cool to do this using the non-available or messy JGI data to help them sort it out and go for a higher impact paper.