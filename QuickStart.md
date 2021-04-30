Formula implemented in I❤️LA are designed to look similar to how they would be written on a chalkboard. 

A multiplication of two matrices ```A``` and ```B``` by I❤️LA is as easy as follows.
```
c = A B

where

A: ℝ^(2 × 3)
B: ℝ^(3 × 2)
``` 

Assume we need to solve a linear equation ```Ax = b``` where ```A``` is a ```n×n``` matrix and ```b``` is a n vector. We can solve ```x``` by I❤️LA as follows.
  
```
x = A⁻¹b

where

b: ℝ^n
A: ℝ^(n × n)
``` 

If we want to calculate the sum value for each row in a matrix ```A``` and save the result to a sequence, I❤️LA needs only one statement to do this.
```
x_i = sum_j A_i,j

where

A: ℝ^(n × n)
``` 

It's also convenient to define a sparse matrix, we can specify the dimensions and the value directly. The following example uses defines a ```n×n``` sparse matrix ```A```, it has value 1 for positions in a 2 dimension set ```E```.
```
A_i,j = { 1 if (i,j) ∈ E
          0 otherwise

where

A: ℝ^(n × n)
E: {ℤ²}
```


# Next steps
[Formula demos](demos) displays many formula and I❤️LA implementation side-by-side.

[Gallery](Gallery) shows each formula in detail including the output C++, Python and Latex code.

[Basics](Basics) will go into the details of I❤️LA grammar.