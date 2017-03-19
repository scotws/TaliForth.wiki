# Various Words

## KEY? ( -- f ) 

### Simple test

`: KKK BEGIN KEY? IF ." Got " KEY EMIT SPACE THEN AGAIN ;`

Note if you don't have some form of interrupt enabled, this loop will go on forever.


## WITHIN ( n1 n2 n3 -- f ) ANSI core ext
[ANSI Forth WITHIN](http://forth-standard.org/standard/core/WITHIN)  
[Gforth WITHIN](https://www.complang.tuwien.ac.at/forth/gforth/Docs-html/Numeric-comparison.html)  

The numbers are `( test low high )`, where `test` is either larger than or equal (!) to `low` and smaller than `high`.  The word must work with both signed and unsigned numbers, but not with a mix. ANSI points out that the following implementation does **not** work: `: WITHIN  >R OVER < 0= SWAP R> < AND`  

### Reference implementation
ANSI Forth: `: WITHIN ( test low high -- flag )  OVER - >R - R> U< ;`  

### Simple test

n1 | n2 | n3 | Result
-- | -- | -- | --
2 | 1 | 3 | true
0 | 1 | 3 | false
4 | 1 | 3 | false
1 | 1 | 3 | true
3 | 1 | 3 | false
