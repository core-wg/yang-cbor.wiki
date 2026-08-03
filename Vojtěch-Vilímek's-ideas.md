Content of this page is **work in progress**. Please, treat this as suggestions or draft material.
This page you will find partially structured ideas about improvements and found issues with the YANG CBOR specifications.

## IANA YANG SIDs Registry, Updates to the Process
Shrink the allocated SID range for typedef only modules to something smaller then 50 numbers. I would like to have these around 5 numbers in the range.

Preallocate the SID ranges for (relevent) YANG modules from IETF RFC.

Populate the SID File subregistry with (at least unpublished) SID Files.

I believe all IETF YANG modules should have SID Files generated. However the unconstrained YANG modules (for example from NETCONF WG)
do **NOT** need to have 16-bit or lower SID ranges, I think 64-bit is still good. The 32-bit SID range is most likely the best option.

## RFC 9595: SID File

## RFC 9254: YANG CBOR
Work on bridging the gab between `application/yang-data+cbor; id=sid` and `application/yang-data; id=name`.

## CORECONF (draft-ietf-core-comi)
The 'unified' datastore semantics issues should be resolved.

Preallocate the numbers for CoAP Content-format.

Fix the CoAP examples so that they follow the CoAP diagnostic notation.

Work on the SID File / SID number discovery methods. These methods should be most likely optional.

## Constrained YANG Library (draft-ietf-core-yang-library)
I suggest adding optional link to the unconstrained YANG Library. This will allow unconstrained node to dynamically build the whole
data model together with SID Files.

## YANG CBOR Metadata (draft-ietf-core-yang-metadata)
Add example SID Files with 'annotation'-typed SID assignments.

## Idea: CORECONF Datastores with Atomicity Support

## Idea: CORECONF Data Tree Instance Discovery Extension

## TODO: Write a draft for YANG Schema Mounts
We lack rules how to encode YANG Schema mount node paths using SIDs.
