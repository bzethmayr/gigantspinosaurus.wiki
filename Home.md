# [MAR](./MAR)
A minimal attestation record - along with a piece of media, it encodes where, when, and from what angle it was captured. This is salted, signed, and published outward to one or more permanent ledgers, and along the media as the seed of a chain of hashes, each of which is convolved with the frame as a steganographic watermark. At the end of capture, we publish a signed attestation that the capture ended, using the same salt as the starting attestation, which includes the final hash value.

## what? why?
It is ridiculously expensive to fake media containing this information.

# gigantspinosaurus

## why this name.
Because it's a stegosaur, and I'd already used the names acanthosaurus and stegosaurus for previous steganography experiments.

## no. this is a terrible name.
Well, this is a core library and/or reference implementation, vs an application. Have you seen some of these library names?

