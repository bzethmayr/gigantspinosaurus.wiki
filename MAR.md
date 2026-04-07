## MAR - Minimal Attestation Record
A datatype and ABI that contains the minimum information necessary to capture the physical frame of reference of a piece of media.

### the MAR
Contains
- a seed/nonce
- a frame index
- the hash from the prior frame, or more seed.
- a time in UTC epoch-seconds
- a geoposition
- a viewing angle
- the hash of the prior information
- an unattested version

When published, contains
- the signature of the above information (excepting version)