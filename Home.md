# e_alto - An Application Layer Transport Optimization (ALTO) Server written in Erlang

e_alto is provides support for the IETF Application Layer Transport Optimization (ALTO) specification [RFC 7285](https://datatracker.ietf.org/doc/rfc7285/) as well as some extensions based upon the [ALTO Working Group](https://datatracker.ietf.org/wg/alto/charter/) proposals and discussions on the mailing list - alto@ietf.org.

Unlike a traditional ALTO server which is the origin of its content, e_alto is intended to work with JSON documents that may have come from another source.  In other words, e_alto **_can_** be the source of information or it could be an **_aggregator_** from other ALTO sources. 

## Status
This project is Alpha and is currently adding tests and fixes as required to pass all test cases in the IETF 93 interop document [Interoperability Testing of the ALTO Protocol](https://datatracker.ietf.org/doc/draft-roome-alto-interop-ietf93/).  It also requires 

1. Coarse grained Endpoint Cost searches (using metrics from a CostMap when no direct measurement between the Endpoints exists).  
2. Restructuring of the FilterInfo in order to optimize Coarse Grain searches.