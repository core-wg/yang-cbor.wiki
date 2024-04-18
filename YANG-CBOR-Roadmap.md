This page details the various specifications that connect YANG, CBOR, and CoAP.

## YANG-CBOR

The approved documents specifying YANG-CBOR are:

* [RFC 9254](https://www.rfc-editor.org/rfc/rfc9254.html): Encoding of Data Modeled with YANG in the Concise Binary Object Representation (CBOR)
* [draft-ietf-core-sid-24](https://datatracker.ietf.org/doc/draft-ietf-core-sid/) YANG Schema Item iDentifier (YANG SID)

This work has previously occurred in the [CORE WG](https://datatracker.ietf.org/wg/core/documents/) but future work will occur in the [CBOR WG](https://datatracker.ietf.org/wg/cbor/documents/).  This includes:

* [Stand-in Tags for YANG-CBOR](https://datatracker.ietf.org/doc/draft-bormann-cbor-yang-standin/)
* [Nascent work on representing Metadata Annotations in YANG-CBOR](https://datatracker.ietf.org/doc/draft-bormann-cbor-yang-metadata/)

## CORECONF

CORECONF, a CoAP-oriented analog of RESTCONF that also employs YANG-CBOR, is defined in:

* [draft-ietf-core-comi-17](https://datatracker.ietf.org/doc/draft-ietf-core-comi/) CoAP Management Interface (CORECONF)
* [draft-ietf-core-yang-library-03](https://datatracker.ietf.org/doc/draft-ietf-core-yang-library/) Constrained YANG Module Library

The CORECONF document itself is near completion and will be the base of a revision of the Constrained YANG Module Library document.