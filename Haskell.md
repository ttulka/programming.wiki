Haskell is a **purely functional statically typed lazy** programming language.
- functions have *no side effects*
- functions are *referential transparent* (same result for calls with the same parameters)
- Haskell has *type inference*
- you can’t set a variable to one value and then set it to something else later on
- Haskell won’t execute functions until it needs to show you a result

## GHCi
```
:l <source-file-without-.hs-suffix>  -- load a source code
:r                                   -- reload the file
```

## Basics
```haskell
if x > 100 then x else x * 2 -- the `else` clause is mandatory
```

## Functions
```haskell
doubleMe x = x + x
doubleMe 4         -- 8

doubleUs x y = x * 2 + y * 2
doubleUs 4 9       -- 26
doubleUs 2.3 34.2  -- 73.0
```

## List
Lists in Haskell are homogeneous data structure.
- strings are just lists of chars
- `[1,2,3]` is just syntactic sugar for `1:2:3:[]`

```haskell
[]                   -- empty list
0:[1,2]              -- [0,1,2]
[1,2] ++ [3,4,5]     -- [1,2,3,4,5]
'A':" SMALL CAT"     -- "A SMALL CAT"
"Steve Buscemi" !! 6 -- B
[1,2,3] !! 0         -- 1
[1,2,3] !! 1         -- 2
[1,2,3] !! 3         -- *** Exception: index too large
```
```haskell
b = [[1,2,3,4],[5,3,3,3],[1,2,2,3,4],[1,2,3]]
b ++ [[1,1,1,1]]  -- [[1,2,3,4],[5,3,3,3],[1,2,2,3,4],[1,2,3],[1,1,1,1]]
[6,6,6]:b         -- [[6,6,6],[1,2,3,4],[5,3,3,3],[1,2,2,3,4],[1,2,3]]
b !! 2            -- [1,2,2,3,4]
```
```haskell
[3,2,1] > [2,10,100]  -- True
[3,4,2] > [2,4]       -- True
[3,4,2] == [3,4,2]    -- True 
```
```haskell
-- [head][--------tail----------]
-- [----------init--------][last]

head [5,4,3,2,1]  -- 5
tail [5,4,3,2,1]  -- [4,3,2,1]
last [5,4,3,2,1]  -- 1
init [5,4,3,2,1]  -- [5,4,3,2]
```
```haskell
length [1,2,3]    -- 3
null [1,2,3]      -- False
null []           -- True
reverse [1,2,3]   -- [3,2,1]
take 2 [1,2,3]    -- [1,2]
take 0 [1,2,3]    -- []
take 9 [1,2,3]    -- [1,2,3]
drop 2 [1,2,3]    -- [3]
drop 0 [1,2,3]    -- [1,2,3]
drop 9 [1,2,3]    -- []
maximum [1,2,3]   -- 3
minimum [1,2,3]   -- 1
sum [1,2,3,4]     -- 10
product [1,2,3,4] -- 24
elem 2 [1,2,3]    -- True
elem 2 [3,4,5]    -- False
```

## Resources
- Miran Lipovača: Learn You a Haskell for Great Good!