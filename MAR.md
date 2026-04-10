## MAR - Minimal Attestation Record
A datatype and ABI that contains the minimum information necessary to capture the physical frame of reference of a piece of media.

### the MAR
Contains
- a version
- a seed/nonce
- a frame index
- the hash from the prior frame, or more seed.
- a time in UTC epoch-seconds
- a geoposition
- a viewing angle
- the hash of the prior information

When published, contains
- the signature of the above information

### the [ABI](./ABI-reference)
Prioritizes obviousness and self-description over size.

Example (random data - will not validate. formatted poorly - will not parse):
```text
{   v   e   r   :   0 2 ,   n   o   n   c   e   :   -76 c   
-8 Y   19 -18 o   -125 ,   i   n   d   e   x   :   0 0 0 
0 ,   p   r   i   o   r   S   H   4   _   8   :   0 0 0 
0 0 0 0 0 ,   u   t   c   E   p   o   c   h   S   e   
c   o   n   d   s   :   A   -38 v   24 d   v   E   -94 ,   p   
o   s   i   t   i   o   n   :   {   v   e   r   :   0 0 ,   
D   N   L   a   t   :   -64 1   -39 n   ~   -105 -64 -64 ,   D   
E   L   o   n   g   :   -64 T   -47 k   :   ,   -26 27 ,   M   
U   p   :   -64 -99 15 1 -66 -54 11 \   ,   n   o   r   t   
h   :   U   _   N   O   R   T   H   }   ,   o   r   i   e   n   
t   a   t   i   o   n   :   {   v   e   r   :   0 1 ,   Q   
W   :   ?   -45 -120 H   &   -35 -58 -128 ,   Q   X   :   ?   -47 
-29 l   -54 -55 &   -96 ,   Q   Y   :   -65 -74 `   -19 -46 -108 
-64 -64 ,   Q   Z   :   ?   -113 "   13 k   -124 -67 0 ,   f   
r   a   m   e   :   {   v   e   r   :   0 4 ,   x   :   U   
_   H   A   N   D   ,   y   :   U   _   V   E   R   T   ,   z   
:   U   _   F   A   C   E   ,   h   a   n   d   e   d   :   U   
_   H   A   N   D   ,   n   o   r   t   h   :   U   _   N   O   
R   T   H   }   }   ,   c   u   r   r   e   n   t   S   H   4   
_   8   :   s   R   -115 j   -39 1   G   !   ,   s   i   g   n   
a   t   u   r   e   :   {   v   e   r   :   0 2 ,   e   d   
2   5   5   1   9   P   u   b   :   -75 7   26 i   -90 -94 I   
-111 15 -117 -119 Z   -42 25 -11 p   o   _   &   -61 :   -55 &   
-121 f   -82 -42 S   l   -1 -104 a   ,   e   d   2   5   5   1   
9   :   -58 O   -120 -122 -82 d   -1 11 n   -88 25 |   -24 d   
|   -30 R   23 -52 -84 -63 f   26 .   -45 -102 4   f   -111 -49 
=   l   -4 -40 -75 -127 -54 -52 -74 11 M   -126 s   -64 2   -34 
-121 i   -39 20 j   -82 -6 -44 32 -4 -14 +   /   -80 -103 -26 
-88 -12 }   }   
```