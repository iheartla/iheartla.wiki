Formula implemented in I❤️LA are designed to look similar to how they would be written on a chalkboard. 

Multiplying two matrices ```A``` and ```B``` in I❤️LA is as easy as:
```
c = AB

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

If we want to calculate the summation for each row in a matrix ```A``` and save the result to a sequence, I❤️LA needs only one statement.
```
x_i = sum_j A_i,j

where

A: ℝ^(n × n)
``` 

The following example defines a ```n×n``` sparse matrix ```A``` with dimensions ```n×n```, it has value 1 for positions in a 2 dimension set ```E```.
```
A_i,j = { 1 if (i,j) ∈ E
          0 otherwise

where

A: ℝ^(n × n)
E: {ℤ²}
```


# Next steps
[Formula demos](demos) displays many formula and I❤️LA implementation side-by-side, you can copy the code directly.

[Gallery](Gallery) shows each formula in detail including the description, the output C++, Python and Latex code.

[Basics](Basics) will go into the details of I❤️LA grammar.