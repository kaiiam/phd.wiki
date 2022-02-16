
Job at BCODMO 

###

[Parameters Roadmap & Timeline](https://docs.google.com/spreadsheets/d/10Mp0STw0GlDNiqX6t1-VDqPstxcj19M72qr-OXNUHZU/edit#gid=0)

## Documentation:

https://app.gitbook.com/@bcodmo/spaces

## Git repos:

https://github.com/jaclynsaunders/AWS_BCODMO_UI_dev

https://github.com/BCODMO/Ontology_Lookup_Service

### Trello

[Data Managers - Parameter Mapping](https://trello.com/b/zy2sQTEM/data-managers-parameter-mapping)

[bco-dmo-semantic-data-project](https://trello.com/b/LQA6p4oU/bco-dmo-semantic-data-project)


see [drive folder](https://drive.google.com/drive/u/0/folders/162WnSf6H8VH36z8A7OQb1rU9aoa1xPaz)


### Amazon EC image:


2nd image: with 32 GiB RAM and 8 CPUs

`aws ec2 start-instances --instance-ids i-033969982186d628e`

`aws ec2 describe-instances --instance-ids i-033969982186d628e`

`ssh -i ~/.ssh/kai-ontology.pem ubuntu@PublicDnsName` e.g. PublicDnsName: `ec2-3-94-80-12.compute-1.amazonaws.com`

`aws ec2 stop-instances --instance-ids i-033969982186d628e`


EC2 instance: http://ec2-18-234-75-158.compute-1.amazonaws.com/ 

private SSH key https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html

kai-ontology.pem file in `/Users/kai/Desktop/software/kai-ontology.pem`

```
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAixsWotdkECew7aWE2H536QByOzGWalpDWUx0/Un2DoLly/OG
pXc9bcmtqcDmbKLm0BXj3lyLGwlEvFQs/ZBATBel+nBvHALOHxd9vJvjMgeavzFj
Q3v1MQRmkT6IvSAFL8fNmq1UlCZ9pThdugdQRhmrHYOR9O4Yfz4EZZYaeMxH9ZoQ
UjG/SHAl7VyiMHSyLeaYBONPTiSqqtcNS42nW60U/7akWeYYUWiRa3tQleS/UuQ6
VxZu8RLwe8zdSM/5XzXgEpazmV933mQ8JuvXLcrV+w6pw2PXvBi5FXrFIKPZMedR
XjFNL+R9VuceKmw/g1xNhAF1snrUAxMIHiPf5QIDAQABAoIBADSRvSE3IwKT7WIx
/h1O1gQA/ipul/iDOhaCNWgPTmS3hR5pXsYjZNybrfyMAMinW3DiBOZgtNU30HkX
mpUMsa/P9BLL8MF2Me1AFG11wAuFIi8E/A1hyAyJLDXRmx1V/3/KE2JUBLWkQjFx
NsJ5xxVm1+rkcQFOBYX4qmZYXuKceSJn6YuVGVmQ9FrP8J13srXbnnH
oQD6NQgABtDlX4Yt9SruGzWvWWdeK4U2pHk0bCADeXGRWdGhcHqtGo05K4xqbQzK
Fb3kRJL5oPGUwjmIuE0xYHZTzIZquuRxudLte/tGB4wY922reJEkPtauf/XpVT6I
KUI/wYECgYEAzkL3rZKKaiZllQsILdfhTz9GxktbB/T/iH7HxZhFMuUBJG61aXb5
lOIb543HPfNogYdoy/4DFoGlx5Q4mjb+WZu3PyqhVtLWrY0N7PszNC4q3pxFoWLP
cAVpUe6FTh2kTbdspsCLSJqifHcLkKcns7KlqCruPFnZbkgnQaaWoaECgYEArKZu
N6hDZXmTCN7LizPSvvW0OKgudA5MHm2clHuRaKBWOO6RPejE7pe7fP+HSNdkHhbf
qmyfZj129thlrrZe4Rkyj6QacPIssvc5PO1p6Q5CT0IIXY5UMpCpPvz9meJfxd3Y
puidYK6qF5enLFLvpBwT3pdhB4AKNMn8t/tHH8UCgYB1NCh5QOPWHatrXbFwG1O0
LEiTNQ6tHtJ1RVVPOo9XtDlJ8n6zRx/bMgCZOz8UPNQNhlxOTjCDAXiqR9dCCi3N
zWX7RsYXCAdk5toa50LZS8KgbDxE0Fj/VpPaMqcdFErgvnHG73I192iNQTgZImK1
AbaQMJTfRk7/E5D7BSZjAQKBgCMBe8d9Lm0cwVtDETIgR9LALtJuBz0wyO5Ce0T/
6PO1zsWsWXacA5H84d7uUJfMVFhleuQrMgag38YdCkDqaUJqwX2uYE4WTEndJpXb
7WV7pqY7VUbi3N+DxU0oLqNM6u5LlOoCsCYyQ/qUnSi3iC9WIhE30EydAXTCn6MO
J9WhAoGBAJyVpx2DH7F81keZFJLsci6bk6MDqjXAZKgdrvFLH/sN2aCf5d7z3kj9
uQ1/+YH6AB1GJxdtMFX67XVcSSfzEFd7j3/GWCuVHcrGr1qjMbXD7lVjO/Sy1M9/
GXZ4BhGp4VGyx+Rm/IShisLgCvTzDW7+vCJc44CuRqSjvL3+fVtV
-----END RSA PRIVATE KEY-----
```


Start/Stop instances:

https://docs.aws.amazon.com/cli/latest/reference/ec2/start-instances.html

https://docs.aws.amazon.com/cli/latest/reference/ec2/stop-instances.html


credentials for using AWSCLI to start/stop the instance:

Access Key: AKIAXLAGZQJYV4BFJSUI

Secret Key: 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


Follow this to log in: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html

### ESIP

[2021-04-08_vocabularies_in_the_marine_world](https://drive.google.com/drive/folders/1UkO4uqGKEqA0OcbxzicPJ_nHKDS4anZg) links to presentations including mine.

### OBO

https://www.youtube.com/channel/UCUT0MwXxAFnekhsSJVmHTJw

### DM meetings:

[Weekly DM Meeting Agenda and Notes](https://docs.google.com/document/d/1-3jRSbqjPbj6D0FKszxPW9RAZe-rcdcgv8GJ6ZAmD8w/edit#)

[2021 BCODMO folder](https://drive.google.com/drive/folders/1PQaXjRbz2brDCMW5oxdx7HdqMbgKWXtE)

## older

[Parameters for Omics Accessions](https://docs.google.com/spreadsheets/d/1YQvOkqvhxoOffWbWLj8-8eNoEtppi9RTBs9eMOgH130/edit#gid=0) integrate into Operational module. [Guidance on ‘Omics Data Submissions](https://docs.google.com/document/d/1ycqVbFIfi2dNG7jIUzK1IewYowAcZ9-hKFNfrbomP1o/edit) from Jaci. `

SPARQL query though that returns all the master parameters that are currently active 

```
https://lod.bco-dmo.org/browse/?query=SELECT+DISTINCT+%3FmasterParam+%3FshortDesc+%3Fdefinition+%3FshortName%0D%0AWHERE+%7B+%0D%0A%3FmasterParam+odo%3AhasParameterShortDescription+%3FshortDesc+.+%0D%0A%3FmasterParam+owl%3Adeprecated+0+.+%23Binay+-+only+show+those+that+are+not+deprecated%0D%0AOPTIONAL+%7B%0D%0A%3FmasterParam+skos%3Adefinition+%3Fdefinition+.+%0D%0A%3FmasterParam+odo%3AhasParameterShortName+%3FshortName.%0D%0A%7D%7D
```

Some possible goals for year2
```
1) DM docs (TRAINING DMS)
2) taxonomny (finish bio modules)
3) constraints (coordinate with Jaci)
4) back catologue (coordination meeting september)
5) UNITS
```



First image with less memory: (OLD)

1. Start: `aws ec2 start-instances --instance-ids i-059495b44127b2561`
2. Get the DNS name `aws ec2 describe-instances --instance-ids i-059495b44127b2561`
3. ssh in: `ssh -i ~/.ssh/kai-ontology.pem ubuntu@PublicDnsName`, e.g. PublicDnsName: `ec2-54-91-81-141.compute-1.amazonaws.com`
4. Stop: `aws ec2 stop-instances --instance-ids i-059495b44127b2561`
