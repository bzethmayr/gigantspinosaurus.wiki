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

### the ABI
Prioritizes obviousness and self-description over size.

Example (random data - will not validate):
```text
{   n   o   n   c   e   :   9 -6 @   -82 K   <   -86 -75 ,   
i   n   d   e   x   :   0 0 0 0 ,   p   r   i   o   r   
S   H   4   _   8   :   0 0 0 0 0 0 0 0 ,   u   
t   c   E   p   o   c   h   S   e   c   o   n   d   s   :   A   
-38 v   17 w   v   -56 -76 ,   p   o   s   i   t   i   o   n   
:   {   D   N   L   a   t   :   -65 -36 16 g   -62 -42 -52 0 
,   D   E   L   o   n   g   :   @   U   -121 -31 +   -54 30 :   
,   M   U   p   :   -64 -92 .   -87 C   2   <   14 ,   n   o   
r   t   h   :   U   _   N   O   R   T   H   ,   v   e   r   :   
0 0 }   ,   o   r   i   e   n   t   a   t   i   o   n   :   
{   Q   W   :   -65 -30 -59 1 -31 -127 -67 T   ,   Q   X   :   
?   -58 <   -10    1 -69 32 ,   Q   Y   :   -65 -37 -21 n   
+   7 )   $   ,   Q   Z   :   -65 -18 30 r   -48 -65 H   $   
,   f   r   a   m   e   :   {   x   :   U   _   H   A   N   D   
,   y   :   U   _   V   E   R   T   ,   z   :   U   _   F   A   
C   E   ,   h   a   n   d   e   d   :   U   _   H   A   N   D   
,   n   o   r   t   h   :   U   _   N   O   R   T   H   ,   v   
e   r   :   0 3 }   ,   v   e   r   :   0 0 }   ,   c   
u   r   r   e   n   t   S   H   4   _   8   :   2 P   -40 B   
m   22 U   -2 ,   s   i   g   n   a   t   u   r   e   :   {   
e   d   2   5   5   1   9   P   u   b   :   M   (   -35 -21 D   
-57 -11 -106 $   -17    -120 O   Z   -117 2   h   3 H   -77 -100 
-20 -118 -119 k   -43 -71 -44 -110 M   -14 -49 x   -   -102 -51 -41 
-15 -70 -16 27 -46 (   -106 -43 !   \   A   -86 ,   -52 -41 `   
-28 [   y   -62 c   15 )   ;   24 -125 -7 ,   e   d   2   5   
5   1   9   :   -98 -29 -64 -116 -101 -30 e   -80 A   J   19 -100 
-123 -39 -119 v   -11 7   H   -31 |   -5 ,   m   -96 -53 -60 [   
-20 d   9 C   21 -30 <   w   e   -   28 -68 -105 11 14 -123 
-36 -75 27 `   -57 2 -62 Z   -38 (   -69 u   -87    -19 y   
-60 -63 -72 -120 -74 )   6   -88 -11 31 -75 5   3   ;   J   1 
F   -16 -54 M   -43 "   }   -29 28 <   -62 30 a   -54 <   -100 
-61 s   S   Z   -114 9 30 -33 9 -78 -123 9 !   -54 _   7 
24 \   D   15 -47 W   -109 -114 r   19 25 27 -40 -118 -91 ?   
14 q   h   U   ,   v   e   r   :   0 0 }   ,   v   e   r   
:   0 0 }
```