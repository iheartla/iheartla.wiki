Formula implemented in I❤️LA are designed to look similar to how they would be written on a chalkboard. 

Multiplying two matrices ```A``` and ```B``` in I❤️LA is as easy as:
```
c = AB

where

A: ℝ^(2 × 3)
B: ℝ^(3 × 2)
``` 

Suppose you want to solve a linear system of equations ```Ax = b``` where ```A``` is an ```n×n``` matrix and ```b``` is an n-vector. You can solve for ```x``` in I❤️LA as follows.
  
```
x = A⁻¹b

where

b: ℝ^n
A: ℝ^(n × n)
``` 

In I❤️LA, to sum each row of a matrix ```A``` and store the result as a sequence of vectors, you could write:
```
x_i = sum_j A_i,j

where

A: ℝ^(n × n)
``` 

The following example defines an ```n×n``` sparse matrix ```A``` with 1 at elements from a set ```E``` of pairs of integers:
```
A_i,j = { 1 if (i,j) ∈ E
          0 otherwise

where

A: ℝ^(n × n)
n: ℤ
E: {ℤ²}
```


# Next steps
[Formula demos](demos) displays many formulas and their I❤️LA implementations side-by-side. You can copy the I❤️LA code directly. The [Gallery](Gallery)  shows more details about each of these formulas, including the papers they come from and the output C++, Python and Latex code.

[Basics](Basics) goes into more details about I❤️LA programs.