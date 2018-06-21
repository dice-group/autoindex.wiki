Run the code using mvn clean package and mvn clean spring-boot:run OR using docker as mentioned in ReadMe.

Code in post construct would create an Empty Elastic Search Database.

# Options to populate data in Elastic Search:

Use the test UI for easy way to populate Elastic Search with Data(http://localhost:9091/index.html). Alternatively we can also populate data by POST Requests.
 
In the UI page, There are three ways to index the data. 

1. Specify a valid public end point URL.

For example: www.dbpedia.org/sparql. This will work with default Select Queries present in application.properties.

Other public end points like wikidata etc is also fine but the select Query would have to be modified. Further details and interfaces on modifying Select Queries present in ReadMe.md. 

2. Provide a RDF Dump and index the data present in it. It can be any RDF file formats like ttl, tsv, N-triples etc.  

3. Index any hardcoded key value pair. This is particularly good for small search options.
