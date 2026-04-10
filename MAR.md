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

Example (random data - will not validate. formatted poorly - will not parse):
```text
{   n   o   n   c   e   :   L   11 -30 )   -8 ^   16 -25 ,   
i   n   d   e   x   :   0 0 0 0 ,   p   r   i   o   r   
S   H   4   _   8   :   0 0 0 0 0 0 0 0 ,   u   
t   c   E   p   o   c   h   S   e   c   o   n   d   s   :   A   
-38 v   20 19 -119 -37 #   ,   p   o   s   i   t   i   o   n   
:   {   D   N   L   a   t   :   -64 G   -109 -79 )   -12 15 -24 
,   D   E   L   o   n   g   :   @   U   12 -123 -118 -114 k   -108 
,   M   U   p   :   @   -78 m   -43 -79 -26 x   -34 ,   n   o   
r   t   h   :   U   _   N   O   R   T   H   ,   v   e   r   :   
0 0 }   ,   o   r   i   e   n   t   a   t   i   o   n   :   
{   Q   W   :   ?   -38 7   #   -75 21 -81 -24 ,   Q   X   :   
-65 -79 9   -125 -20 3   N   32 ,   Q   Y   :   -65 -37 %   -30 
-16 h   9   -56 ,   Q   Z   :   -65 -56 C   N   -36 c   7   8   
,   f   r   a   m   e   :   {   x   :   U   _   H   A   N   D   
,   y   :   U   _   V   E   R   T   ,   z   :   U   _   F   A   
C   E   ,   h   a   n   d   e   d   :   U   _   H   A   N   D   
,   n   o   r   t   h   :   U   _   N   O   R   T   H   ,   v   
e   r   :   0 3 }   ,   v   e   r   :   0 0 }   ,   c   
u   r   r   e   n   t   S   H   4   _   8   :   -67 8 &   -66 
0   -19 Y   (   ,   s   i   g   n   a   t   u   r   e   :   {   
e   d   2   5   5   1   9   P   u   b   :   -66 \   -71 -41 -46 
N   -86 -1 +   -93 P   t   -18 -127 H   '   -1 -94 -46 -82 o   
-22 -34 -38 8   -85 0   F   2 -50 -85 -46 ,   e   d   2   5   
5   1   9   :   -6 9   ?   -15 {   11 -87 :   -126 -122 -4 -107 
^   26 y   A   -7 I   A   -74 !   -99 &   -108 27 p   -36 -118 
20 )   -41 -127 16 -109 !   -4 -126 x   26 D   g   -127 Q   +   
-25 \   -84 10 t   "   -40 24 -51 -74 -84 ]   -75 N   26 32 
-124 -60 -62 5 ,   v   e   r   :   0 0 }   ,   v   e   r   
:   0 0 }
```