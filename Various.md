# Various Words

## KEY? ( -- f ) 

```
: kkk begin key? if ." Got " key emit space then again ;
```
Note if you don't have some form of interrupt enabled, this loop will go on forever.


## WITHIN ( n1 n2 n3 -- f ) 

n1 | n2 | n3 | Result
-- | -- | -- | --
2 | 1 | 3 | true
0 | 1 | 3 | false
4 | 1 | 3 | false
1 | 1 | 3 | true
3 | 1 | 3 | false