Like many projects the time to progress to a 1.0 release will be long.  However, the server will be usable once it reaches Beta status.

## Path to Beta
_Release Goal:_ Usable ALTO Server

1. Add Coarse grain searches to the Endpoint Cost service.
2. Pass the ALTO 93 interop tests.
3. Automatically start the Server.

## Path to 0.9
_Release Goal:_ Aggregation of multiple ALTO Servers

1. ALTO Update Support - [ALTO Incremental Updates Using Server-Sent Events (SSE)](https://datatracker.ietf.org/doc/draft-roome-alto-resource-attr/?include_text=1)
2. Origin Property - A property in the property service that notes the IRD(s) for Endpoints and other entity domains as they are supported.
3. _Stretch Goal_ - Unified Properties - [Extensible Property Maps for the ALTO Protocol](https://datatracker.ietf.org/doc/draft-roome-alto-unified-props/)

**_Limitation_** - This release assumes no conflict between ALTO origins, i.e. no two ALTO sources are providing updates for the same entity/endpoint.

## Path to 0.95
_Release Goal:_ Combination of multiple ALTO sources on the same Entity/Endpoint

1. JSON Path protection specification and assertion.
2. Conflict Free JSON updates
3. Vector-Clocks for JSON updates
4. Update History Recovery
5. _Stretch Goal_ - Strong Eventual Consistency of JSON udpates