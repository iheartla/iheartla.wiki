# Quickstart
The following example shows the declarations for different types in the parameter block.
```
a ∈ ℝ : a real number
b ∈ ℤ : an integer
c ∈ ℝ^n: An n-dimensional real vector
d ∈ ℝ^(m × n): A non-square matrix
e ∈ { ℤ² }: A set of pairs of integers
f ∈ ∅ → ℝ^(3×3): A function with parameters returning a 3×3 matrix
g_i ∈ ℝ^(n × n): A sequence of square matrix
```

# Grammar
I❤️LA supports six different types of parameters: ```Scalar```, ```Vector```, ```Matrix```, ```Set```, ```Function``` and ```Sequence```.

## Scalar
Scalar is be defined as follows.
```
scalar_type = 'scalar' | 'ℝ' | 'ℤ';
```
```ℝ``` represents real value and ```ℤ``` means integer. Keyword ```scalar``` is the same as ```ℝ```.

We can define scalar parameters ```a```,```b```,```c``` inside ```where``` block as follows.
```
a: scalar : a scalar value
b: ℝ : a real number
c: ℤ : an integer
```
## Vector
Vector is be defined as follows.
```
vector_type = 'vector' {hspace} '(' {hspace} dimension {hspace}')'
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} '(' {hspace} dimension {hspace}')'
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} dimension
    ;
```
We can use ```ℝ``` and ```ℤ``` to specify data type in vector. Keyword ```vector``` means real type. ```dimension``` tells the size of vector.

We can define vector parameters ```A```,```B```,```C``` inside ```where``` block as follows, all of them have dimension ```n```.
```
A: vector(n) : a vector with real type
B: ℝ^(n) : a vector with real value 
C: ℤ^n : a vector with integers
```
## Matrix
Matrix is be defined as follows.
```
matrix_type = 'matrix' {hspace} '(' {hspace} dimension  {hspace} ',' {hspace} dimension {hspace}')'  {{hspace}+ matrix_attribute}
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} '(' {hspace} dimension  {hspace} '×' {hspace} dimension {hspace}')'  {{hspace}+ matrix_attribute}
    ;
```
The grammar is similar to Vector, we need two ```dimension``` to specify the matrix.

We can define matrix parameters ```A```,```B```,```C``` inside ```where``` block as follows, all of them have dimensions ```n×n```.
```
A: matrix(n, n) : a matrix with real type
B: ℝ^(n × n) : a matrix with real value
C: ℤ^(n × n) : a matrix with integers
```

## Set
Set is be defined as follows.
```
set_type
    = '{' {hspace} ('ℝ'|'ℤ') {hspace} {'×' {hspace} ('ℝ'|'ℤ') {hspace} }'}'
    | '{' {hspace} ('ℝ'|'ℤ') {hspace} '^' {hspace} integer {hspace} '}'
    | '{' {hspace} (/\u211D/ | /\u2124/) {/[\u2070\u00B9\u00B2\u00B3\u2074-\u2079]/} {hspace} '}'    
    ;
```
In addition to ```ℝ``` and ```ℤ```, we also support several unicode strings ```⁰```,```¹```,```²```,```³```,```⁴```,```⁵```,```⁶```,```⁷```,```⁸```,```⁹``` to specify the dimension for the set.

We can define set parameters ```a```,```b```,```c``` inside ```where``` block as follows.
```
a: { ℝ × ℝ } : a 2 dimensional set with real type
b: { ℤ^2 }: a 2 dimensional set with int type
c: { ℤ² } : a 2 dimensional set with int type
```
## Sequence
We don't have a separate rule to define a sequence. Instead we rely on general data types(```Scalar```,```Vector```, ```Matrix```, ```Set``` and ```Function```) and identifier with subscript to specify a sequence.

The subscript can be any identifier, it only means the parameter is a sequence. However if two or more sequences use the same subscript, then it means they have the same length or dimension.

We can define sequence parameters ```A```,```B```,```C```,```D```,```E``` inside ```where``` block as follows, ```A``` and ```B``` have the same length. ```D``` and ```E``` have the same length
```
A_i: matrix(n, n) : a sequence of matrice
B_i: ℝ^n : a sequence of vector
C_j: scalar : a sequence of scalar
D_k: { ℤ² } : a sequence of set
E_k: ℤ -> ℤ : a sequence of function
```


## Function
The grammar for function is defined in [Functions](Functions) and [Builtin Functions](Builtin-Functions) pages