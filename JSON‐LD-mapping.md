<!-- --- title: JSON-LD mapping -->

## Problems and Challenges

### Related to existing API

#### Flat JSON

*Problem*: The API `/search` endpoint returns a flat JSON representation for each audio clip,
with depth 1 (all properties have directly primitive type values).
This leads to overuse of "shortcut" properties defined only for the purpose of this mapping.

*Proposed solution (short term)*: This JSON structure may be at least partially enriched
(see for example the "Richer JSON" examples below).
Even with relatively small changes (the maximum depth would be 2, no more),
mapping to JSON-LD is greatly simplified. Furthermore, having a slightly richer structure,
could increase the readability also for a developer using just JSON.

#### Flat API

*Problem*: The AudioCommons API don't offer a way to explore the integrated repository:
the only way to get the data about an audio clip is from a search, even if the client already
knows the audio clip identifier; there is no way to access data on the author, the collection, etc.
even if this information is available in the source repository API.
This is a limit considering both REST API principles and Linked Data principles
(in the latter case under the lens of JSON-LD mapping). 

*Proposed solution (long term)*: The AudioCommons ecosystem (through the API mediator or other means) should provide access to a standard view of all the main categories of concepts (e.g., audio clips, authors, collections).
The view should be accessible through a GET HTTP(S) request that includes in the path the identifier and
returns a JSON description paired by an appropriate JSON-LD context.

#### Unspecified JSON Syntax/Semantics

*Problem*: The JSON returned for each result of a `/search` query (each audio clip) is not described.
Specifically without a reference the semantics are potentially ambiguous:
e.g., what is the meaning of `.timestamp`? what are the possible values of `.format` and what is its
meaning in the case of modular formats (container format + encoding formats)?

*Proposed solution (short term)*: The mapping to the ontology should be a mean also to define well the JSON syntax and semantics.

#### Multiple values disallowed

*Problem*: For some of the properties of an audio clip it would seem natural to allow multiple
values (e.g., authors, audio files). While this multiplicity may exist in the original services, is then lost in the JSON offered by the mediator for each audio clip.

*Proposed solution (short term)*: Analyse thoroughly concrete cases and enrich JSON structure
by replacing some single-valued properties with array-valued properties (For a partial example see the "Richer JSON" examples below).

### Related to Audio Commons ontology

#### Missing Service Description

*Problem*: The description of the services is not part of the ontology and it has not been specified yet
how an existing vocabulary/ontology for the description of services will be used.

*Proposed solution (short/medium term)*: Analyse how to integrate the Audio Commons with existing
vocabularies/ontologies for the description of services (e.g., hydra).
Map the service description and metadata of Audio Commons API using the chosen vocabulary(ies).

## Examples:
* [[Example responses with basic JSON|Example-responses-for-endpoints-(basic-JSON-output)]]
* Example responses adding JSON-LD mapping
  * `/search`:
    1. [Same JSON + JSON-LD 1.0](./Search-Example:-Simple-JSON-&-JSON‐LD-1.0)
    2. [Same JSON + JSON-LD 1.1](./Search-Example:-Simple-JSON-&-JSON‐LD-1.1)
    3. [Same JSON + JSON-LD 1.2](./Search-Example:-Simple-JSON-&-JSON‐LD-1.2)
    4. [Tuned JSON + JSON-LD 1.0](./Search-Example:-Tuned-JSON-&-JSON‐LD-1.0)
    5. [Tuned JSON + JSON-LD 1.1](./Search-Example:-Tuned-JSON-&-JSON‐LD-1.1)
    6. [Richer JSON + JSON-LD 1.0](./Search-Example:-Richer-JSON-&-JSON‐LD-1.0)
    7. [Richer JSON + JSON-LD 1.1](./Search-Example:-Richer-JSON-&-JSON‐LD-1.1)
