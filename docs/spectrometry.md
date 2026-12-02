# Search for mass spectra

This manual describes how mass spectrum data is represented in the IDSM database and how it can be queried. It covers the ontologies and classes used for representation, the entity types that make up a record, the similarity functions available in SPARQL, and worked query examples.

## Ontologies

To fully represent the data, we opted for a general upper-level ontology, namely the Semanticscience Integrated Ontology (SIO). This ontology, which specialises in biomedical research and knowledge discovery, provides users with general descriptions of objects, processes, and their attributes. Using SIO, each entry of a mass spectrum database is represented as an experiment, which generates a mass spectrum from an input compound.

Attributes in the SIO ontology represent independent entities, enabling types from other ontologies to be assigned. Specifically, we assigned types from the PSI–MS controlled vocabulary for attributes related to mass spectrometry, and from the Chemical Information Ontology (CHEMINF) (Hastings et al. 2011) for attributes related to compound properties.

Another advantage of the SIO ontology is that it is used by the PubChemRDF and ChEMBL datasets, so representing the selected mass spectrum databases in this way seamlessly integrates with the overarching data model used in IDSM.

In addition to the SIO ontology, the following ontologies are employed to represent selected datasets: the Units of Measurement Ontology (UO) (Rijgersberg et al. 2011), used for units of measured values; the Dublin Core Metadata Initiative Metadata Terms (DCMI Usage Board 2020), used to express basic information about mass spectrum libraries and experiments; the vCard ontology (W3C 2014b), used to express information about submitters; and the Simple Knowledge Organization System (SKOS) ontology (W3C 2009), used to cross-link entities from different datasets.

The prefixes related to the ontologies used are as follows:

| prefix | namespace |
|---|---|
| `rdf` | http://www.w3.org/1999/02/22-rdf-syntax-ns# |
| `rdfs` | http://www.w3.org/2000/01/rdf-schema# |
| `xsd` | http://www.w3.org/2001/XMLSchema# |
| `sio` | http://semanticscience.org/resource/ |
| `obo` | http://purl.obolibrary.org/obo/ |
| `dcterms` | http://purl.org/dc/terms/ |
| `vcard` | http://www.w3.org/2006/vcard/ns# |
| `skos` | http://www.w3.org/2004/02/skos/core# |
| `ms` | http://bioinfo.uochb.cas.cz/rdf/v1.0/ms# |

## Data model

A record from a source mass spectroscopy dataset is represented as the mass spectrometry experiment (class `sio:SIO_001180`). The measured compound (class `sio:SIO_011125`) is related to the experiment as its input (property `sio:SIO_000230`). Similarly, the mass spectrum (class `obo:MS_1000294`) is related to the experiment as its output (property `sio:SIO_000229`). The mass spectrum entity refers (via property `sio:SIO_000300`) to the mass spectrum literal containing its own measured data, that is, the intensities of the mass-to-charge ratios.

The experiment, input compound, and output mass spectrum contain attributes encoded as separate entities. Each attribute has a type (property `rdf:type`) and a value (property `sio:SIO_000300`). Where necessary, the attribute also carries a unit (property `sio:SIO_000221`) in addition to the value.

The experiment parameters, such as ion mode or collision energy, are encoded as attributes of appropriate types derived from the PSI–MS vocabulary and linked to the experiment (property `sio:SIO_000553`). Attributes representing chemical qualities and compound identifiers are categorised based on appropriate types from the CHEMINF ontology and linked to a compound (properties `sio:SIO_000011` and `sio:SIO_000672`, respectively). In the case of the mass spectrum, its SPLASH identifier is represented in a similar way.

If the original record contains annotations of peaks, each annotated peak is represented as a separate entity (class `obo:MS_1000231`) and connected to the spectrum as its component part (property `sio:SIO_000313`) on a given mass-to-charge ratio position (property `sio:SIO_000056`).

Annotations of experiments (called tags in the MoNA database) and peaks are encoded as entities of the annotation type (class `sio:SIO_001166`) and related to the corresponding entity (property `sio:SIO_000254`).

To preserve information about the origins of the records, the experiments are organised (property `sio:SIO_001278`) into datasets (class `sio:SIO_000089`) based on their original sources. Each experiment is also connected (property `sio:SIO_000066`) to a person (class `vcard:Individual`) who submits the corresponding original record into the original database.

The basic relationships between main entities are expressed in the following graph:

```mermaid
graph TD
    peak["peak"]:::green
    spectrum["spectrum"]:::green
    experiment["experiment"]:::green
    compound["compound"]:::green
    library["library"]:::green
    submitter["submitter"]:::green
    annotation["annotation"]:::yellow
    parameter["parameter"]:::yellow
    identifier_param["identifier (param)"]:::yellow
    descriptor["descriptor"]:::yellow
    identifier_spec["identifier (spec)"]:::yellow

    experiment -- "sio:SIO_000229 (has output)" --> spectrum
    experiment -- "sio:SIO_000230 (has input)" --> compound
    spectrum -- "sio:SIO_000369 (has component part)" --> peak
    experiment -- "sio:SIO_000066 (has provider)" --> submitter
    experiment -- "sio:SIO_001278 (is data item in)" --> library
    experiment -- "sio:SIO_000255 (has annotation)" --> annotation
    peak -- "sio:SIO_000255 (has annotation)" --> annotation
    compound -- "sio:SIO_000552 (has parameter)" --> parameter
    compound -- "sio:SIO_000671 (has identifier)" --> identifier_param
    compound -- "sio:SIO_000008 (has attribute)" --> descriptor
    spectrum -- "sio:SIO_000671 (has identifier)" --> identifier_spec

    classDef green fill:#ccffcc,stroke:#333,color:#000
    classDef yellow fill:#ffff99,stroke:#333,color:#000
```

### Entities

This section describes the entity types that make up a mass spectrum record in IDSM and the properties available on each of them.

#### Experiment

The experiment entity describes a mass spectrometry experiment (process) that generates a mass spectrum (process output) for a given compound (process input). Each experiment entity can have the following (outgoing) properties:

| property | name | value |
|---|---|---|
| `rdf:type` | type | `sio:SIO_001180` (mass spectrometry experiment) |
| `sio:SIO_000230` | has input | [instance of compound](#compound) |
| `sio:SIO_000229` | has output | [instance of spectrum](#spectrum) |
| `sio:SIO_000066` | has provider | [instance of submitter](#submitter) |
| `sio:SIO_001278` | is data item in | [instance of library](#library) |
| `sio:SIO_000255` | has annotation | [instance of annotation](#annotation) |
| `sio:SIO_000552` | has parameter | [instance of parameter](#experiment-parameters) |
| `dcterms:created` | created | `xsd:date` literal |
| `dcterms:dateAccepted` | curated | `xsd:date` literal |
| `dcterms:modified` | updated | `xsd:date` literal |

##### Experiment parameters

Process parameters are coded as separate entities. Each entity has its own type, and depending on the type it may also have a value and an optional unit for that value. The following properties are possible:

| property | name |
|---|---|
| `rdf:type` | type |
| `sio:SIO_000300` | has value |
| `sio:SIO_000221` | has unit |

Below are the allowable parameter types, the corresponding value types, and possible units, if applicable:

| parameter | type | value class | unit class |
|---|---|---|---|
| ms level | `obo:MS_1000511` | `xsd:int` | no unit |
| ionization mode | `obo:MS_1000129` (negative)<br>`obo:MS_1000130` (positive) | no value | no unit |
| ionization type | `obo:MS_1000070` (APCI)<br>`obo:MS_1000071` (CI)<br>`obo:MS_1000073` (ESI)<br>`obo:MS_1000074` (FAB)<br>`obo:MS_1000075` (MALDI)<br>`obo:MS_1000258` (FI)<br>`obo:MS_1000389` (EI)<br>`obo:MS_1000398` (nanoES) | no value | no unit |
| precursor type | `obo:MS_1002813` | `xsd:string` | no unit |
| precursor mz | `obo:MS_1000744` | `xsd:float` | `obo:MS_1000040` (mz) |
| instrument type | `obo:MS_1000463` | `xsd:string` | no unit |
| instrument model | `obo:MS_1000031` | `xsd:string` | no unit |
| retention time | `obo:MS_1000894` | `xsd:float` | `obo:UO_0000010` (second)<br>`obo:UO_0000031` (minute)<br>or none |
| collision energy | `obo:MS_1000045` | `xsd:float` | `obo:UO_0000218` (volt)<br>`obo:UO_0000248` (kilovolt)<br>`obo:UO_0000266` (electronvolt)<br>or none |
| collision energy ramp | `obo:MS_1002013` (start)<br>`obo:MS_1002014` (end) | `xsd:float` | `obo:UO_0000218` (volt)<br>`obo:UO_0000266` (electronvolt)<br>or none |
| normalized collision energy | `obo:MS_1000138` | `xsd:float` | `obo:UO_0000190` (ratio unit) |
| normalized collision energy ramp | `obo:MS_1002218` (start)<br>`obo:MS_1002219` (end) | `xsd:float` | `obo:UO_0000190` (ratio unit) |

#### Compound

Each compound is represented by a standalone entity. The following (outgoing) properties are possible:

| property | name | value |
|---|---|---|
| `rdf:type` | type | `sio:SIO_011125` (molecule)<br>ClassyFire class<br>ChEBI class |
| `skos:closeMatch` | related to | MeSH class |
| `sio:SIO_000231` | is input in | [instance of experiment](#experiment) |
| `sio:SIO_000008` | has attribute | [instance of descriptor](#compound-descriptors) |
| `sio:SIO_000671` | has identifier | [instance of identifier](#compound-identifiers) |

##### Compound descriptors

Various properties of a compound (arising from its structure) are coded as its descriptors. Each descriptor has its own type and value, and optionally a unit of that value. The following properties are possible:

| property | name |
|---|---|
| `rdf:type` | type |
| `sio:SIO_000300` | has value |
| `sio:SIO_000221` | has unit |

Below are the allowable descriptor types, the corresponding value types, and possible units, if applicable:

| descriptor name | descriptor class | descriptor value class | descriptor unit class |
|---|---|---|---|
| molfile | `sio:SIO_011120` | `xsd:string` | no unit |
| name | `sio:CHEMINF_000043` | `xsd:string` | no unit |
| InChI | `sio:CHEMINF_000113` | `xsd:string` | no unit |
| InChIKey | `sio:CHEMINF_000059` | `xsd:string` | no unit |
| molecular formula | `sio:CHEMINF_000042` | `xsd:string` | no unit |
| SMILES | `sio:CHEMINF_000018` | `xsd:string` | no unit |
| exact mass | `sio:CHEMINF_000217` | `xsd:float` | `obo:UO_0000055` (molar mass) |
| monoisotopic mass | `sio:CHEMINF_000218` | `xsd:float` | `obo:UO_0000055` (molar mass) |

##### Compound identifiers

A compound identifier is represented as a separate entity having its own type and string value:

| property | name |
|---|---|
| `rdf:type` | type |
| `sio:SIO_000300` | has value |

The following types of compound identifiers are possible:

| identifier name | identifier class |
|---|---|
| CAS registry number | `sio:CHEMINF_000446` |
| HMDB identifier | `sio:CHEMINF_000408` |
| ChEBI identifier | `sio:CHEMINF_000407` |
| ChemSpider identifier | `sio:CHEMINF_000405` |
| KEGG identifier | `sio:CHEMINF_000409` |
| LipidMaps identifier | `sio:CHEMINF_000564` |
| PubChem compound identifier (CID) | `sio:CHEMINF_000140` |
| PubChem substance identifier (SID) | `sio:CHEMINF_000141` |

#### Spectrum

Each mass spectrum is represented as a separate entity, which has the measured spectrum as its literal value. If the spectrum contains annotated peaks, these are represented as component parts of the spectrum.

| property | name | value |
|---|---|---|
| `rdf:type` | type | `obo:MS_1000294` (mass spectrum)<br>`obo:MS_1000579` (MS1 spectrum)<br>`obo:MS_1000580` (MSn spectrum) |
| `sio:SIO_000232` | is output of | [instance of experiment](#experiment) |
| `sio:SIO_000671` | has identifier | [instance of identifier](#spectrum-identifiers) |
| `sio:SIO_000369` | has component part | [instance of peak](#annotated-peak) |
| `sio:SIO_000300` | has value | `ms:spectrum` literal |

##### Spectrum identifiers

A spectrum identifier is represented as a separate entity having its own type and string value:

| property | name |
|---|---|
| `rdf:type` | type |
| `sio:SIO_000300` | has value |

The following types of spectrum identifiers are possible:

| identifier name | identifier class |
|---|---|
| SPLASH key | `obo:MS_1002599` |

#### Annotated peak

If a spectrum contains an annotation of a peak, this peak is represented as a standalone entity, which allows the annotation to be attached to the peak. The mz value of the peak represents its position in the spectrum.

| property | name | value |
|---|---|---|
| `rdf:type` | type | `obo:MS_1000231` (peak) |
| `sio:SIO_000313` | is component part of | [instance of spectrum](#spectrum) |
| `sio:SIO_000255` | has annotation | [instance of annotation](#annotation) |
| `sio:SIO_000056` | position | `xsd:float` literal |

#### Annotation

Annotations are represented as separate entities that can be attached either to a peak or to an experiment (in this case, they are equivalent to MoNA tags).

| property | name | value |
|---|---|---|
| `rdf:type` | type | `sio:SIO_001166` (annotation) |
| `sio:SIO_000254` | is annotation of | [instance of experiment](#experiment) or [peak](#annotated-peak) |
| `sio:SIO_000300` | has value | `xsd:string` literal |

#### Library

Individual experiments (spectra) are grouped into datasets based on their origin. These datasets are represented as (data) libraries.

| property | name | value |
|---|---|---|
| `rdf:type` | type | `sio:SIO_000089` (dataset) |
| `sio:SIO_001277` | has data item | [instance of experiment](#experiment) |
| `dcterms:title` | title | `xsd:string` literal |
| `dcterms:description` | description | `xsd:string` literal |

#### Submitter

This entity describes information about the person who submitted the record to the original dataset.

| property | name | value |
|---|---|---|
| `rdf:type` | type | `vcard:Individual` |
| `sio:SIO_000064` | is provider of | [instance of experiment](#experiment) |
| `vcard:given-name` | first name | `xsd:string` literal |
| `vcard:family-name` | last name | `xsd:string` literal |
| `vcard:hasEmail` | email address | email IRI |
| `vcard:organization-name` | institution | `xsd:string` literal |

## Custom functions

A number of custom functions for mass spectrometry can be used directly in SPARQL queries, as described below.

### Greedy cosine

Calculates the cosine similarity score between two spectra.

```sparql
ms:cosineGreedy(?spectrum_1, ?spectrum_2, ?tolerance, ?mz_power, ?intensity_power)
```

The cosine score aims at quantifying the similarity between two mass spectra. The score is calculated by finding best possible matches between peaks of two spectra. Two peaks are considered a potential match if their m/z ratios lie within the given `tolerance`. The underlying peak assignment problem is here solved in a greedy way. This can perform notably faster, but does occasionally deviate slightly from a fully correct solution (as with the Hungarian algorithm, see [Hungarian Cosine](#hungarian-cosine)). In practice this will rarely affect similarity scores notably, in particular for smaller tolerances. The implementation of this function (as well as this description) was taken from [the matchms project](https://matchms.readthedocs.io/en/latest/api/matchms.similarity.CosineGreedy.html).

The function has these optional parameters:

- **tolerance**: Peaks will be considered a match when <= tolerance apart. Default is `0.1`.
- **mz power**: The power to raise m/z to in the cosine function. The default is `0`, in which case the peak intensity products will not depend on the m/z ratios.
- **intensity power**: The power to raise intensity to in the cosine function. The default is `1`.

### Hungarian cosine

Calculate cosine similarity score between two spectra (using Hungarian algorithm).

```sparql
ms:cosineHungarian(?spectrum_1, ?spectrum_2, ?tolerance, ?mz_power, ?intensity_power)
```

The cosine score aims at quantifying the similarity between two mass spectra. The score is calculated by finding best possible matches between peaks of two spectra. Two peaks are considered a potential match if their m/z ratios lie within the given `tolerance`. The underlying peak assignment problem is here solved using the Hungarian algorithm. This can perform notably slower than the greedy implementation in [Greedy Cosine](#greedy-cosine), but does represent a mathematically proper solution to the problem. The implementation of this function (as well as this description) was taken from [the matchms project](https://matchms.readthedocs.io/en/latest/api/matchms.similarity.CosineHungarian.html).

The function has these optional parameters:

- **tolerance**: Peaks will be considered a match when <= tolerance apart. Default is `0.1`.
- **mz power**: The power to raise m/z to in the cosine function. The default is `0`, in which case the peak intensity products will not depend on the m/z ratios.
- **intensity power**: The power to raise intensity to in the cosine function. The default is `1`.

### Modified cosine

Calculate ‘modified cosine score’ between mass spectra.

```sparql
ms:modifiedCosine(?spectrum_1, ?spectrum_2, ?shift, ?tolerance, ?mz_power, ?intensity_power)
```

The modified cosine score aims at quantifying the similarity between two mass spectra. The score is calculated by finding best possible matches between peaks of two spectra. Two peaks are considered a potential match if their m/z ratios lie within the given `tolerance`, or if their m/z ratios lie within the tolerance once a mass-shift is applied. The mass shift is simply the difference in precursor-m/z between the two spectra. See [Watrous et al.](https://www.pnas.org/content/109/26/E1743) (PNAS, 2012) for further details. The implementation of this function (as well as this description) was taken from [the matchms project](https://matchms.readthedocs.io/en/latest/api/matchms.similarity.ModifiedCosine.html).

The function has these optional parameters:

- **tolerance**: Peaks will be considered a match when <= tolerance apart. Default is `0.1`.
- **mz power**: The power to raise m/z to in the cosine function. The default is `0`, in which case the peak intensity products will not depend on the m/z ratios.
- **intensity power**: The power to raise intensity to in the cosine function. The default is `1`.

## Query examples

The following examples of SPARQL queries illustrate how mass spectra stored in IDSM can be searched and combined with other data stored in IDSM or in other databases (available via a SPARQL endpoint).

### Example 1: Find similar spectra

The example query selects all compounds whose spectra are similar to a given mass spectrum query. To calculate similarities between mass spectra, the cosine similarity algorithm is used.

```sparql
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX ms: <http://bioinfo.uochb.cas.cz/rdf/v1.0/ms#>

# select compounds whose spectra are similar to a given spectrum
SELECT ?COMPOUND ?SCORE WHERE
{
  # bind the spectrum query into variable ?MSQUERY
  BIND("""39:5 40:6 44:1 63:6 76:6 91:7 113:6
          114:2 115:5 142:3 170:3 171:7 182:6
          210:100 212:2"""^^ms:spectrum AS ?MSQUERY)

  # select all spectra and corresponding input compounds
  ?EXPERIMENT sio:SIO_000230 ?COMPOUND. # has input 
  ?EXPERIMENT sio:SIO_000229 ?SPECTRUM. # has output
  ?SPECTRUM sio:SIO_000300 ?MSVALUE. # has value

  # compute similarities between the spectrum query and the selected spectra
  BIND(ms:cosineHungarian(?MSQUERY, ?MSVALUE) as ?SCORE)

  # keep only results with similarity scores of at least 0.85
  FILTER(?SCORE >= 0.85)
}
ORDER BY DESC(?SCORE)
```

### Example 2: Find compounds containing a substructure

The example query selects mass spectra of compounds that contain the structure of aspirin as their substructure. The query structure is encoded by SMILES.

```sparql
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX sachem: <http://bioinfo.uochb.cas.cz/rdf/v1.0/sachem#>

# select spectra of compounds that contain a given substructure
SELECT ?COMPOUND ?SPECTRUM ?MSVALUE WHERE 
{
  # search for compounds containing the substructure
  ?COMPOUND sachem:substructureSearch [
      sachem:query "CC(=O)OC1=CC=CC=C1C(=O)O";
      sachem:tautomerMode sachem:inchiTautomers ].

  # select mass spectra of the compounds found
  ?EXPERIMENT sio:SIO_000230 ?COMPOUND. # has input 
  ?EXPERIMENT sio:SIO_000229 ?SPECTRUM. # has output
  ?SPECTRUM sio:SIO_000300 ?MSVALUE. # has value
}
```

### Example 3: Find compounds tested positive against a target protein

The example query selects mass spectra of compounds that tested positive against the target `protein:ACCQ9UPY5` (cystine/glutamate transporter).

```sparql
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX bao: <http://www.bioassayontology.org/bao#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX protein: <http://rdf.ncbi.nlm.nih.gov/pubchem/protein/>
PREFIX vocab: <http://rdf.ncbi.nlm.nih.gov/pubchem/vocabulary#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

# select spectra of compounds that tested positive against a given target
SELECT DISTINCT ?COMPOUND ?SPECTRUM ?MSVALUE WHERE 
{
  # select mass spectra of compounds
  ?EXPERIMENT sio:SIO_000230 ?COMPOUND. # has input 
  ?EXPERIMENT sio:SIO_000229 ?SPECTRUM. # has output
  ?SPECTRUM sio:SIO_000300 ?MSVALUE. # has value  

  # select pubchem equivalents of the compounds
  ?COMPOUND skos:closeMatch ?PUBCHEM_COMPOUND.

  # limit them to those that tested positive against the target
  ?BIOASSAY bao:BAO_0000209 ?MEASUREGROUP. # has measure group
  ?MEASUREGROUP obo:RO_0000057 protein:ACCQ9UPY5. # has participant
  ?MEASUREGROUP obo:OBI_0000299 ?ENDPOINT. # has specified output
  ?ENDPOINT vocab:PubChemAssayOutcome vocab:active.
  ?ENDPOINT obo:IAO_0000136 ?SUBSTANCE. # is about
  ?SUBSTANCE sio:CHEMINF_000477 ?PUBCHEM_COMPOUND. # has normalized counterpart
}
```

### Example 4: Find spectra similar to those of compounds active against a target protein

The example query selects mass spectra that are similar to the mass spectra of compounds that tested positive against the target `protein:ACCQ9UPY5` (cystine/glutamate transporter).

```sparql
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX bao: <http://www.bioassayontology.org/bao#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX protein: <http://rdf.ncbi.nlm.nih.gov/pubchem/protein/>
PREFIX vocab: <http://rdf.ncbi.nlm.nih.gov/pubchem/vocabulary#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX ms: <http://bioinfo.uochb.cas.cz/rdf/v1.0/ms#>

# select spectra similar to spectra of compounds tested positive against a given target
SELECT DISTINCT ?SPECTRUM ?MSVALUE WHERE
{
  # select spectra of compounds that tested positive against the target
  {
    SELECT DISTINCT ?MSQUERY WHERE
    {
      # select mass spectra of compounds
      ?EXPERIMENT sio:SIO_000230 ?COMPOUND. # has input
      ?EXPERIMENT sio:SIO_000229 ?SPECTRUM. # has output
      ?SPECTRUM sio:SIO_000300 ?MSQUERY. # has value

      # select pubchem equivalents of the compounds
      ?COMPOUND skos:closeMatch ?PUBCHEM_COMPOUND.

      # limit them to those that tested positive against the target
      ?BIOASSAY bao:BAO_0000209 ?MEASUREGROUP. # has measure group
      ?MEASUREGROUP obo:RO_0000057 protein:ACCQ9UPY5. # has participant
      ?MEASUREGROUP obo:OBI_0000299 ?ENDPOINT. # has specified output
      ?ENDPOINT vocab:PubChemAssayOutcome vocab:active.
      ?ENDPOINT obo:IAO_0000136 ?SUBSTANCE. # is about
      ?SUBSTANCE sio:CHEMINF_000477 ?PUBCHEM_COMPOUND. # has normalized counterpart
    }
  }

  # select all mass spectra
  ?SPECTRUM sio:SIO_000300 ?MSVALUE.

  # compute similarities between the spectrum queries and the selected spectra
  BIND(ms:cosineGreedy(?MSQUERY, ?MSVALUE) as ?SCORE)

  # keep only results with similarity scores of at least 0.85
  FILTER(?SCORE >= 0.85)
}
```

### Example 5: Find compounds occurring in reactions involving L-glutamate

The example query selects mass spectra of compounds that occur in reactions that involve L-glutamate (CHEBI:29985). To select compounds based on their occurrence in reactions, the Rhea service is used.

```sparql
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX chebi: <http://purl.obolibrary.org/obo/chebi/>
PREFIX sachem: <http://bioinfo.uochb.cas.cz/rdf/v1.0/sachem#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rh: <http://rdf.rhea-db.org/>
PREFIX CHEBI: <http://purl.obolibrary.org/obo/CHEBI_>

# select mass spectra of compounds that occur in reactions which involve CHEBI:29985
SELECT ?COMPOUND ?SPECTRUM WHERE
{
  # use Rhea to select compounds occurring in reactions in which CHEBI:29985 occurs
  SERVICE <https://sparql.rhea-db.org/sparql>
  {
    SELECT DISTINCT ?CHEBI WHERE
    {
      ?rhea rdfs:subClassOf rh:Reaction .
      ?rhea rh:side/rh:contains/rh:compound ?compound .
      ?rhea rh:side/rh:contains/rh:compound ?compound1 .
      ?compound (rh:chebi|(rh:reactivePart/rh:chebi)|(rh:underlyingChebi/rh:chebi)) CHEBI:29985.
      ?compound1 rh:chebi ?CHEBI
    }
  }

  # select InChI descriptors of the ChEBI compounds found
  ?CHEBI chebi:inchi ?INCHI.

  # select all spectra and corresponding input compounds
  ?EXPERIMENT sio:SIO_000230 ?COMPOUND. # has input 
  ?EXPERIMENT sio:SIO_000229 ?SPECTRUM. # has output
  ?SPECTRUM sio:SIO_000300 ?MSVALUE. # has value

  # filter out compounds having the proper InChI descriptors
  ?COMPOUND sio:SIO_000008 ?DESCRIPTOR. # has attribute
  ?DESCRIPTOR rdf:type sio:CHEMINF_000113. # InChI descriptor
  ?DESCRIPTOR sio:SIO_000300 ?INCHI. # has value
}
```
