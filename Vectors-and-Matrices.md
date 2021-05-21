# Quickstart
## Vector
In the following example, ```a```  is a vector with size ```3``` and ```b``` is a vector with size ```4```.
```
a = (1, 2, 3)
b = (a, 4)
```
## Matrix: element-wise declaration
The following example defines matrix ```C``` as the addition of ```A``` and ```B```.
```
C_ij = A_ij + B_ij

where

A: ℝ^(n × n) 
B: ℝ^(n × n) 
```
## Matrix: block-wise declaration
In the following example, ```a``` and ```b``` are the same ```2×2``` matrix 
```
a = [1 2
     3 4]
b = [1 2; 3 4]
```
## Matrix: conditional declaration
We've already seen this in [QuickStart](QuickStart). The following example defines an ```n×n``` sparse matrix ```A``` with 1 at elements from a set ```E``` of pairs of integers.  
```
A_i,j = { 1 if (i,j) ∈ E
          0 otherwise

where

A: ℝ^(n × n)
n: ℤ
E: {ℤ²} 
```
## Matrix: diagonal declaration
The following example defines an ```n×n``` diagonal sparse matrix ```B``` from a vector `v`.
```
B_ii = v_i

where

v ∈ ℝ^n
```

# Grammar
Vectors and matrices are the core components in our language. Inside a block matrix, vectors are just special matrices with column dimension be ```1```. We'll show how to define and use them. The types are defined in [Data Types](Data-Types). Here we focus on vectors and matrics in expression.
## Vector
The grammar for vector is as follows.
```
vector = '(' {hspace} exp+:expression {{hspace} ',' {hspace} exp+:expression}+ {hspace} ')'
```
The ```expression``` here can be scalar or vector. 


## Block matrix
The grammar for dense matrix is as follows.
```
matrix = '[' {hspace} rows {hspace} ']' | '⎡' {hspace} rows {hspace} '⎦';
rows = rows {separator_with_space}+ row {hspace}
    | rows {separator_with_space}+
    | row {hspace}
    ;
row = '|' {hspace} row {hspace} '|'
    | row_with_commas {hspace} expr_in_matrix
    | row_with_commas
    | expr_in_matrix
    ;
row_with_commas = row_with_commas {hspace} expr_in_matrix ({hspace} ',' | {hspace}+)
    | {hspace} expr_in_matrix ({hspace} ',' | {hspace}+)
    ;
expr_in_matrix = addition_in_matrix
    | subtraction_in_matrix
    | ['-'] term_in_matrix
    ;
```
We use ```space``` or ```,``` to separate different elements in a row and use ```;``` or ```new line``` to separate different rows. First let's see a very simple matrix. 
```
A = [a 2; b 3]
where
a: scalar
b: scalar
```
```A``` is defined as a ```2×2``` matrix. The first row contains ```a``` and ```2``` while the second row contains ```b``` and ```3```. Outside a matrix, ```space``` means multiplication while it has different meaning inside a matrix. We have to use ```juxtaposition``` or ```*``` for multiplication inside a matrix. In the following example, ``` B``` is a ```2×1``` matrix, the first row is ```a*2``` and the second row is ```b*3```.
```
B = [a2; b3]
where
a: scalar
b: scalar
```

All the elements in ```A``` are scalar value. In addition to scalar value, the element insider a matrix can also be matrix or vector, the matrix then is called a ```block matrix```. In the next example, matrix ```T``` is a ```4×2``` matrix.
```
T = [P Q]
where
P: ℝ ^ (2 × 2): a matrix
Q: ℝ ^ (2 × 2): a matrix
```
If scalar and matrix are used together inside a block matrix, we lift the scalar to a matrix if we can get a valid dimension. 
```
S = [P 0
     1 Q]
where
P: ℝ ^ (2 × 2): a matrix
Q: ℝ ^ (2 × 2): a matrix
```
We do the dimension inference based on each row or each column. In the above example, since ```P``` is a ```2×2``` matrix, we know all the elements in the first row should be a matrix with ```2``` rows and all the elements in the first column should be a matrix with ```2``` columns. Similarly, by the dimension of ```Q```, we can finally infer the dimensions of the lifted matrix for ```0``` and ```1```, they are both regarded as a ```2×2``` matrix with all the elements be ```0``` or ```1```. Finally we know ```S``` is a ```4×4``` matrix.

## Number matrix
Number matrix is defined as follows.
```
number_matrix
    = ('0' | '1') '_' (integer | identifier) {',' (integer | identifier)}
    | ('0' | '1') '_' '(' {hspace}  (integer | identifier) { {hspace} (','|'×') {hspace} (integer | identifier)} {hspace} ')'
    | 'I' '_' (integer | identifier)
    ;
```
Number matrix can only be used ```inside``` the block matrix. It's convenient to represent some sub matrices consisting of numbers. For example, the ```identity matrix``` and ```zeros matrix```.
```
B = [A 1_2,2; 0 0_2,2]
where
A: ℝ ^ (2 × 2): a matrix
```
In the above example, ```1_2,2``` represents a ```2×2``` matrix with ```1```, ```0_2,2``` represents a ```2×2``` matrix with ```0```. With the dimensions of ```A```,  ```1_2,2``` and ```0_2,2```, we can lift scalar ```0``` to a ```2×2``` zeros matrix, then ```B``` will be a ```4×4``` matrix.

For identity matrix, we only need one subscript to specify its dimensions. If ```I``` is used without a subscript inside a block matrix, we can also infer the valid dimensions for it. 
```
C = [A I; 2 I_2]
where
A: ℝ ^ (2 × 2): a matrix
```
Here ```I_2``` represents a ```2×2``` identity matrix and ```I``` is an identity matrix with unknown dimensions. Based on ```A``` and ```I_2```, we can lift ```2``` and ```I``` to ```2×2``` matrices.

## Conditional matrix and diagonal matrix
```
sparse_matrix
    = '{' {hspace} sparse_if_conditions
    {{separator_with_space}+ {hspace} statement {hspace} 'otherwise' }
    {{separator_with_space}+ {hspace} 'is' {hspace} (integer | identifier) {hspace} '×' {hspace} (integer | identifier)}
    ;
sparse_if_conditions
    = sparse_if_conditions {separator_with_space}+ sparse_if_condition
    | sparse_if_condition
    ;
sparse_if_condition
    = statement {hspace} 'if' {hspace} if_condition
    | if_condition  {hspace} ':' {hspace} statement
    ;
```
Sparse matrix use if conditions (More details on [Summations](https://github.com/pressureless/linear_algebra/wiki/Summations#if-conditions) page) to specify values. When defining a sparse matrix, the dimensions have to be specified in the where block. In the following example, we declare a ```10×10``` sparse matrix ```G``` in the where block and define its content in the statement. Parameter ```E``` is a set with 2 dimensions. If the row index and column index are in the set, the value in ```G``` will be the addition of elements with the same indices from matrix ```P``` and ```J```. Otherwise the value is set as ```0```.
```
G_ij = { P_ij + J_ij  if  ( i , j ) ∈ E
0 otherwise

where

G: ℝ ^ (10 × 10): a matrix
P: ℝ ^ (4 × 4): a matrix
J: ℝ ^ (4 × 4): a matrix
E: { ℤ × ℤ } 
```
Another way to define a sparse matrix is to use ```diagonal matrix```. In the following example, ```D``` is defined as a diagonal sparse matrix.
```
D_ii = sum_j A_ij

where

A ∈ ℝ^(n×n) 
```
The output code related to matrix is in [Matrix](Example-Matrix)  page.
