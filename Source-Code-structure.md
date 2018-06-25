### Dependency Injection of Input and Output JSON.

Incoming JSON    : autoindex/request 

Standard Response: autoindex/response

Any POST Request will be converted to class Object of type defined under autoindex/request by Spring's dependency injection. Similarly values set under autoindex/response will be converted to JSON which will be returned to the caller.

Structure of Response is as per W3C standards. Please refer https://www.w3.org/TR/sparql11-results-json/

### Input Source to Index

Fetch from Sparql End Point : autoindex/datasource/sparql

Read from any RDF File      : autoindex/datasource/file

Read any Single Key,value   : autoindex/datasource/custom

### Elastic Search Functions

Configuration to set up Elastic Search : autoindex/es/config 

Structure of Elastic Search Repository : autoindex/es/model

Functionality                          : autoindex/es/repository

### Controller with Rest Interfaces

autoindex/web