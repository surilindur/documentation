# Search for compounds

IDSM supports chemical substructure and similarity searches over the stored datasets without any extension of the SPARQL syntax. The following sections describe how procedure calls are encoded as special triple patterns, which datasets the endpoints cover, and what search procedures are available.

## Search using the Web interface

Small-scale manual searches can be done using
[the Web interface](https://idsm.elixir-czech.cz/sachem), accessible using the browser.
The interface performs automatic result visualisation,
in an effort to serve human-readable results instead of machine-readable ones.
If the data volume grows large, consider using scripts that directly query the SPARQL endpoint.

## Searches within SPARQL using special patterns

To avoid complicating the SPARQL syntax, procedure calls are expressed as triple patterns using special predicate IRIs that identify the procedure. The advantage of this approach is its transparency for the user. Procedure calls, their arguments, and corresponding results can be queried in the same way as the data triplets that are stored persistently in a database.

In our setting, the object of the triple pattern always represents arguments, and the subject of the triple pattern always represents results of the procedure call: result, procedure, argument. The object (argument) in such triplet must be a blank node expressed in abbreviated form (that is, using []). Properties of this blank node are then understood as procedure arguments, and objects of these properties must be constant values or bound variables.

## Procedure arguments and results

During the evaluation, the argument values are passed to the corresponding procedure. IRIs of the arguments are specified in the procedure call definition. Using such mapping brings several advantages: easy specification of default argument values, connection of argument values to their names (specified as IRIs), ability to process any ordering of the arguments, and better description of the arguments by the database ontology.

Results of a procedure call are represented as the subject of the triple pattern. If the procedure returns a simple data type (e.g. a list of URIs), the variable used as the subject is bound to the results of the procedure. To allow returning structured results with more individual values (e.g. compounds matching a given similarity search query, along with their similarity scores), we have defined a special way to represent multi-value results of procedure calls, similar to the way of passing multiple procedure arguments: the subject of the procedure call is also specified as a blank node in abbreviated form, and individual properties of the blank node represent corresponding fields in the structured result value. Objects of these properties are either variables that are bound to the result values during the procedure evaluation, or constants that serve as filters on the result values.

## Supported datasets

The server provides a distinct SPARQL endpoint for each of the supported datasets. Currently supported datasets include:

* PubChem (endpoint `idsm:pubchem`)
* ChEMBL (endpoint `idsm:chembl`)
* ChEBI (endpoint `idsm:chebi`)
* DrugBank (endpoint `idsm:drugbank`)
* Wikidata (endpoint `idsm:wikidata`)

We write the IRI prefix `idsm:` as a shortcut for [https://idsm.elixir-czech.cz/sparql/endpoint/](https://idsm.elixir-czech.cz/sparql/endpoint/) for convenience. Similarly, we write the IRI prefix `sachem:` as a shortcut for [http://bioinfo.uochb.cas.cz/rdf/v1.0/sachem#](http://bioinfo.uochb.cas.cz/rdf/v1.0/sachem#). For example, the dataset specified by `idsm:chebi` is available at IRI [https://idsm.elixir-czech.cz/sparql/endpoint/chebi](https://idsm.elixir-czech.cz/sparql/endpoint/chebi).

## Supported procedure calls

The endpoints support queries that may call the chemical substructure and similarity search procedures on all supported datasets.

### Similarity search

The similarity search procedure call is mapped to property `sachem:similaritySearch`. It accepts the following arguments:

* `sachem:query` specifies the chemical structure to be searched for. Supported query types include SMILES and MDL molecule file. This argument is mandatory.
* `sachem:cutoff` specifies the cutoff for the similarity search (the default value is 0.8, values are in the range of 0 to 1).
* `sachem:topn` sets the upper limit on the count of returned results (default value is "unlimited", specified by -1).

The results of the procedure are compound values with the following properties:

* `sachem:compound`: compound URI
* `sachem:score`: the similarity score of the compound

There is also a simplified variant of the similarity search procedure, mapped to property `sachem:similarCompoundSearch`. It uses the same arguments as `sachem:similaritySearch`, but returns the identified compounds directly as single-value non-structured results.


### Substructure search

The substructure search procedure is mapped to property `sachem:substructureSearch`. It uses the arguments `sachem:query` and `sachem:topn` with the same meaning as in the previous case, together with the following extra arguments:

* `sachem:searchMode` chooses between exact structure and substructure search, using parameter values `sachem:exactSearch` and `sachem:substructureSearch`, respectively.
* `sachem:tautomerMode` chooses between various tautomer handling modes. The value `sachem:ignoreTautomers` disables any tautomerism processing, and the value `sachem:inchiTautomers` uses InChI-derived tautomer matching.
* `sachem:chargeMode` chooses a coalescing mode for unspecified charge values in the query. The value `sachem:defaultChargeAsAny` assumes that unspecified charges act as wildcards, the value `sachem:defaultChargeAsZero` assumes that unspecified charges must match zero, and the value `sachem:ignoreCharges` disables any charge matching.
* `sachem:isotopeMode` chooses a coalescing mode for unspecified isotope values in the query. The value `sachem:defaultIsotopeAsAny` assumes that unspecified isotope values match any isotope, the value `sachem:defaultIsotopeAsStandard` assumes that unspecified isotopes must match the standard isotope of the element, and the value `sachem:ignoreIsotopes` disables any isotope matching.
* `sachem:stereoMode` chooses stereochemistry handling using `sachem:strictStereo` or disables it completely using `sachem:ignoreStereo`.
* `sachem:radicalMode` chooses the handling of free radicals, using either `sachem:ignoreSpinMultiplicity`, which disables it completely, or `sachem:defaultSpinMultiplicityAsZero` and `sachem:defaultSpinMultiplicityAsAny`, which behave like the isotope and charge modes.

The results (that is, the compounds that contain the query as a substructure) are non-structured and returned directly as the subject of the procedure call triplet.
