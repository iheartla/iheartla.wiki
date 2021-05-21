I❤️LA uses 1-based indexing.

In the following example, ```a``` is the sum value of the first row in matrix ```A```, ```b``` is the second item in vector ```B```.
```
a = A_1,1 + A_1,2
b = B_2

where

A: ℝ^(2×2): a matrix
B: ℝ^2 : a vector
```

## Marking a parameter as an "index type"
Because the target language may not use 1-based indexing, integers _in general_ are dubious to use as indices for sequences, vectors, or matrices. Matrices of integers can be annotated as `index` (e.g., `E ∈ ℤ^(n × n) index`), in which case arithmetic involving `E` is prohibited but `E` can be used as sequence, matrix, or vector indices directly, allowing a 0-based language to pass a sequence of 0-based indices to I❤️LA  for direct use.

# Grammar
I❤️LA uses 1-based indexing. If a parameter is used as an index, we provide a way to let users decide whether it will keep the original indexing from the output language. In the parameter block, we can append an optional keyword ```index``` to the end of data type.

In the following example, ```a```, ```b```, ```c``` will keep the original indexing. If the output language is C++, then they will be used as 0 based indexing. If the output language is Matlab (Support in future), then it's the same as without ```index``` keyword.
```
a: ℤ index : an index value
b: ℤ^4 index : an index vector
c: ℤ^(4×4) index: an integer matrix
```

Parameters as index type can not be used in multiplication. If they are used in addition operator, the other operand must be integer type and the result is still an index type. If they are used in subtraction operator, the other operand can be either index type or not. The subtraction between index type value and non-index type value will generate an index type value. The subtraction of two index type value will generate a non-index type value.

In the following example, ```d```, ```e``` are valid index type while ```f``` is an integer value. ```g``` will generate an error.
```
d = a + 1
e = a - c
f = a - b
g = a + b
where
a: ℤ index : an index value
b: ℤ index: an index value
c: ℤ : an integer value 
```