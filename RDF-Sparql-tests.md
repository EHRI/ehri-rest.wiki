Playing around with RDF and Sparql
==================================

 - Exported data from graph using new "export-rdf" command.
 - Fixed array properties by inserting a blank node instead of the missing stuff
 - Imported data into OpenRDF Workbench
 - Without OWLIM backend there doesn't seem to be a way to get inference working. Ideally, we would add something like below and OWL inference would create lots of virtual triples for us (at least as far as I understand it, which isn't very far):

```rdf
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix tp: <http://tinkerpop.com/pgm/ontology#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix vertex: <http://tinkerpop.com/pgm/vertex/> .
@prefix property: <http://tinkerpop.com/pgm/property/> .
@prefix relation: <http://tinkerpop.com/pgm/relation/> .
@prefix ehri: <http://data.ehri-project.eu/> .

ehri:DocumentaryUnit a owl:Class ;
    rdfs:subClassOf tp:Vertex ;
    rdfs:subClassOf [
        owl:Restriction [
            owl:onProperty property:__ISA__ ;
            owl:hasValue "documentaryUnit" 
        ]
    ] .

ehri:Repository a owl:Class ;
    rdfs:subClassOf tp:Vertex ;
    rdfs:subClassOf [
        owl:Restriction [
            owl:onProperty property:__ISA__ ;
            owl:hasValue "repository" 
        ]
    ] .
```

But this doesn't seem to work... ahem. If anyone knows what I'm doing wrong let me know.

As it is, we have to construct these triples manually. The only way I could find to do this in OpenRDF Workbench was to run a CONSTRUCT **query**, download the results (as Turtle, or whatever) and then use the **add** command to import them into the Workbench (there's probably a better way of doing this.) The CONSTRUCT command was:

```rdf
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
PREFIX relation:<http://tinkerpop.com/pgm/relation/>
PREFIX vertex:<http://tinkerpop.com/pgm/vertex/>
PREFIX tp:<http://tinkerpop.com/pgm/ontology#>
PREFIX ehri:<http://data.ehri-project.eu/>
PREFIX xsd:<http://www.w3.org/2001/XMLSchema#>
PREFIX owl:<http://www.w3.org/2002/07/owl#>
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX property:<http://tinkerpop.com/pgm/property/>

CONSTRUCT {
    ?d a ehri:DocumentaryUnit .
    ?r a ehri:Repository .
} WHERE {
   ?d a tp:Vertex ;
      property:__ISA__ "documentaryUnit" .

    ?r a tp:Vertex ;
      property:__ISA__ "repository" .
}
```

This allows us to do queries like the following (fetch the English repository name of documentary unit "us-005521-ms-361"):

```rdf
PREFIX rdfs:<http://www.w3.org/2000/01/rdf-schema#>
PREFIX relation:<http://tinkerpop.com/pgm/relation/>
PREFIX vertex:<http://tinkerpop.com/pgm/vertex/>
PREFIX tp:<http://tinkerpop.com/pgm/ontology#>
PREFIX ehri:<http://data.ehri-project.eu/>
PREFIX xsd:<http://www.w3.org/2001/XMLSchema#>
PREFIX owl:<http://www.w3.org/2002/07/owl#>
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX property:<http://tinkerpop.com/pgm/property/>

SELECT DISTINCT ?name WHERE {
   ?doc a ehri:DocumentaryUnit ;
      property:__ID__ "us-005521-ms-361" ;
      relation:heldBy ?repo .
   ?desc relation:describes ?repo ;
         property:languageCode "eng" ;
         property:name ?name .
}
```