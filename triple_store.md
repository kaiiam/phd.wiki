Commands to get the PM paper 3 triple store and other technology working.

# Tarql

https://tarql.github.io/

https://github.com/tarql/tarql

https://www.bobdc.com/blog/tarql/ blog post about Tarql

### From https://tarql.github.io/docs/:

*requires java 1.8 or abve*

```
git clone https://github.com/cygri/tarql

brew install maven //On my mac linux different

mvn clean install -DskipTests //Make sure to be in the tarql/ directory


### testing

cd target/appassembler //get to tarql executable


sh bin/tarql --ntriples ../../examples/sample-2.sparql ../../examples/TechCrunchcontinentalUSA.csv

```