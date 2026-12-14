# Query with SPARQL

IDSM supports querying through the [SPARQL Protocol](https://www.w3.org/TR/sparql11-protocol/).
This allows IDSM to be accessed in a standard way from different programming languages,
just by using a library/package/command that implements this protocol.
The following sections demonstrate how to access IDSM from the Web interface and using several common languages.
Any language not covered here will also work,
provided it has support for interfacing with servers using the SPARQL protocol.

!!! warning

    The IDSM database contains approximately 400 billion triples,
    which is infeasible to download into memory on normal consumer hardware.
    When writing SPARQL queries, start with a result limit such as `LIMIT 10`,
    and increase this limit or remove it once the final query works.

!!! info

    Executing complex queries may take significant amounts of time, up to several minutes.
    Take this into consideration when setting client-side timeouts,
    and remember to check the default timeouts of the client library you use.

## Query using the Web interface

Small-scale manual exploration and query authoring can be done using
[the Web interface](https://idsm.elixir-czech.cz/sparql), accessible using the browser.
The interface performs automatic result visualisation for supported datasets,
in an effort to serve human-readable results instead of machine-readable ones.
If the data volume grows large, consider using scripts that directly query the SPARQL endpoint.

## Query using Python

To access IDSM from Python, the [SPARQLWrapper](https://sparqlwrapper.readthedocs.io/en/latest/) module can be used.
SPARQLWrapper is a simple Python wrapper around a SPARQL service to remotely execute your queries.
It helps by creating the query invocation and, optionally, converting the result into a more manageable format.

```python
from SPARQLWrapper import JSON
from SPARQLWrapper import SPARQLWrapper

endpoint = "https://idsm.elixir-czech.cz/sparql/endpoint/idsm"

query = """
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

    SELECT * WHERE {
        ?entity rdfs:label ?label
    }
    LIMIT 10
"""

sparql = SPARQLWrapper(endpoint)
sparql.setQuery(query)
sparql.setReturnFormat(JSON)

results = sparql.query().convert()

for result in results["results"]["bindings"]:
   print(result["entity"]["value"] + ", " + result["label"]["value"])
```

## Query using Java

To access IDSM from Java, [Apache Jena](https://jena.apache.org/) can be used.
Jena is a free and open source framework for building Semantic Web and Linked Data applications.
This framework also includes a library for remote querying a SPARQL service.

```java
import org.apache.jena.rdfconnection.RDFConnection;

public class SPARQLQueryExample {
    public static void main(String[] args) {
        String endpoint = "https://idsm.elixir-czech.cz/sparql/endpoint/idsm";
        String query = """
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

            SELECT * WHERE {
              ?entity rdfs:label ?label
            }
            LIMIT 10
            """;

        try(RDFConnection conn = RDFConnection.connect(endpoint)) {
            conn.querySelect(query, (qs) -> {
                System.out.println(qs.get("entity") + ", " + qs.get("label"));
            });
        }
    }
}
```

## Query using the command line

To access IDSM from a shell, the [curl](https://curl.se/) utility can be used.
This is a command-line tool for transferring data specified with URL syntax.
This tool is typically available on most Linux distributions, macOS, and modern versions of Windows.

```bash
endpoint="https://idsm.elixir-czech.cz/sparql/endpoint/idsm"

query='PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT * WHERE {
  ?entity rdfs:label ?label
}
LIMIT 10'

curl --header "Accept: text/csv" --header "Content-Type: application/sparql-query" --data "${query}" "${endpoint}"
```
