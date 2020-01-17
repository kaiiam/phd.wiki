Attempt to re-create [EBI functional pipeline version 4.1](https://www.ebi.ac.uk/metagenomics/pipelines/4.1) on cyverse ``Ubuntu 18_04 NoDesktop Base`` cloud image. 

# FragGeneScan

download from https://sourceforge.net/projects/fraggenescan/files/

get the latest for example ``wget https://sourceforge.net/projects/fraggenescan/files/FragGeneScan1.31.tar.gz/download``

``mv download FragGeneScan1.31.tar.gz``

``tar -zxvf FragGeneScan1.31.tar.gz``

make executable:
``make fgs``

example test: ``./run_FragGeneScan.pl -genome=./example/NC_000913-454.fna -out=./example/NC_000913-454-fgs  -complete=0  -train=454_10``