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

I❤️LA uses 1-based indexing. We provide a way to let users specify whether an input parameter, such as a matrix of integers, contains indices. This allows a 0-based language to pass a sequence of 0-based indices to I❤️LA for direct use. In the following example, ```a```, ```b```, ```c``` are declared to contain indices. If the output language is C++, their values are assumed to be 0-based indices. If the output language is MATLAB, their values are assumed to contain 1-based indices. Either way, the values of `a`, `b`, and `c` can be used to access elements of a vector, matrix, or sequence directly.
```
a: ℤ index : an index value
b: ℤ^4 index : an index vector
c: ℤ^(4×4) index: an integer matrix
```

Parameters that are index types can not be used in multiplication. If they are used in an addition operator, the other operand must be integer type and the result is still an index type. If they are used in subtraction operator, the other operand can be either index type or not. The subtraction between index type value and non-index type value will generate an index type value. The subtraction of two index type value will generate a non-index type value.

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