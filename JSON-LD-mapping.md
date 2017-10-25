<!-- --- title: JSON-LD mapping -->

## Problems and Challenges
### Related to existing API
#### Flat JSON
*Problem*: The API `\search\` endpoint returns a flat JSON representation for each audio clip,
with depth 1 (all properties have directly primitive type values).
This leads to overuse of "shortcut" properties defined only for the purpose of this mapping.
*Proposal*: This JSON structure may be at least partially enriched
(see for example the "Richer JSON" examples below).
Even with relatively small changes (the maximum depth would be 2, no more),
mapping to JSON-LD is greatly simplified. Furthermore, having a slightly richer structure,
could increase the readability also for a developer using just JSON.
## Examples:
* [[Example responses with basic JSON|Example-responses-for-endpoints-(basic-JSON-output)]]
* Example responses adding JSON-LD mapping
  * `/search`:
    1. [Same JSON + JSON-LD 1.0](./Search-Endpoint-LD:-Simple-JSON-+-JSON-LD-1.0)
    2. [Same JSON + JSON-LD 1.1](./Search-Endpoint-LD:-Simple-JSON-+-JSON-LD-1.1)
    3. [Same JSON + JSON-LD 1.2](./Search-Endpoint-LD:-Simple-JSON-+-JSON-LD-1.2)
    4. [Tuned JSON + JSON-LD 1.0](./Search-Endpoint-LD:-Tuned-JSON-+-JSON-LD-1.0)
    5. [Tuned JSON + JSON-LD 1.1](./Search-Endpoint-LD:-Tuned-JSON-+-JSON-LD-1.1)
    6. [Richer JSON + JSON-LD 1.0](./Search-Endpoint-LD:-Richer-JSON-+-JSON-LD-1.0)
    7. [Richer JSON + JSON-LD 1.1](./Search-Endpoint-LD:-Richer-JSON-+-JSON-LD-1.1)
