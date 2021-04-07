https://app.gitbook.com/@bcodmo/spaces

New Job at BCODMO see [drive folder](https://drive.google.com/drive/u/0/folders/162WnSf6H8VH36z8A7OQb1rU9aoa1xPaz)

[Parameters for Omics Accessions](https://docs.google.com/spreadsheets/d/1YQvOkqvhxoOffWbWLj8-8eNoEtppi9RTBs9eMOgH130/edit#gid=0) integrate into Operational module. [Guidance on ‘Omics Data Submissions](https://docs.google.com/document/d/1ycqVbFIfi2dNG7jIUzK1IewYowAcZ9-hKFNfrbomP1o/edit) from Jaci. `

SPARQL query though that returns all the master parameters that are currently active 

```
https://lod.bco-dmo.org/browse/?query=SELECT+DISTINCT+%3FmasterParam+%3FshortDesc+%3Fdefinition+%3FshortName%0D%0AWHERE+%7B+%0D%0A%3FmasterParam+odo%3AhasParameterShortDescription+%3FshortDesc+.+%0D%0A%3FmasterParam+owl%3Adeprecated+0+.+%23Binay+-+only+show+those+that+are+not+deprecated%0D%0AOPTIONAL+%7B%0D%0A%3FmasterParam+skos%3Adefinition+%3Fdefinition+.+%0D%0A%3FmasterParam+odo%3AhasParameterShortName+%3FshortName.%0D%0A%7D%7D
```