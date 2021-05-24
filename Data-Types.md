Types can be real or integer scalars;
[matrices or vectors](Vectors-and-Matrices) of scalars;
[functions](Functions) taking and returning any of the above;
sequences of any of these;
or sets of cartesian products of scalars.
A variable declared with subscripts (e.g., `q_i`)
defines the type of elements of a sequence.

Here are various type declarations:
```
a ∈ ℝ: A real number
k ∈ ℤ: An integer
x ∈ ℝ^n: An n-dimensional real vector
y ∈ ℝ^m: An m-dimensional real vector
B ∈ ℝ^(n × n): A square matrix whose dimensions match x
M ∈ ℝ^(m × n): A non-square matrix
P ∈ { ℝ × ℝ }: A set of pairs of real numbers
E ∈ { ℤ² }: A set of pairs of integers
R_i ∈ ℝ^(3×4): A sequence of 3×4 matrices
q_i ∈ ℝ^m: A sequence of m-dimensional vectors (same length as R_i)
s_j ∈ ℝ^(n_j): A sequence of variable-length vectors
c_j ∈ ℝ: A sequence of real numbers (same length as s_j)
f: ∅ → ℝ^(2×2): A callback function with no parameters returning a matrix
g: ℝ^d → ℝ^(d×d): A callback function mapping a d-vector to a d×d matrix
```

The compiler infers the type of an expression
from the variables and operations involved.
A variable does not need a type declaration if it
is defined (appears on the left-hand side of an equals sign).
The only exception to this rule is when defining a [matrix](Vectors-and-Matrices)
element-wise using a conditional expression,
since the overall dimensions cannot be inferred (see below).
A variable can be defined only once.
Using the type declarations above,
`ax` is an n-dimensional vector,
`Mx+y` is an m-dimensional vector,
and `∑_i ∑_j M_ij` and `yᵀMg(x)x` are real scalars.

A variable defined with a subscript (e.g., `Q_i = ...`) defines the elements of a new variable `Q`. It takes its type from the right-hand side, which must involve an already-defined variable subscripted with `i`. Using the example type declarations above, `Q_i = q_i q_iᵀ` defines a sequence of outer product matrices.

The type checker verifies the compatibility of
matrix, vector, and sequence dimensions
in expressions. For example, `x+y` will report
an error because `x ∈ ℝ^n` while `y ∈ ℝ^m`,
even though n and m are both arbitrary sizes
to be discovered at run-time}.
This extends to the dimensions of function parameters
and return types, so that `g(x)+g(y)`
generates a compiler error.
I❤️LA has no way to define a local function, so all [functions](Functions) must be externally-defined callback functions passed as parameters.

For legacy ASCII support, you can write `matrix(n,n)` instead of `ℝ^(n×n)`, `vector(n)` instead of `ℝ^(n)`, and `scalar` instead of `ℝ`.

# Grammar

I❤️LA supports six different types of parameters: ```Scalar```, ```Vector```, ```Matrix```, ```Set```, ```Function``` and ```Sequence```.

## Scalar
Scalars are declared as follows.
```
scalar_type = 'scalar' | 'ℝ' | 'ℤ';
```
```ℝ``` represents real value and ```ℤ``` means integer. Keyword ```scalar``` is the same as ```ℝ```.

We can declare scalar parameters ```a```,```b```,```c``` inside ```where``` block as follows.
```
a: scalar : a scalar value
b: ℝ : a real number
c: ℤ : an integer
```

## Vector
Vectors are declared as follows.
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
Matrices are declared as follows.
```
matrix_type = 'matrix' {hspace} '(' {hspace} dimension  {hspace} ',' {hspace} dimension {hspace}')'  {{hspace}+ matrix_attribute}
    | ('ℝ'|'ℤ') {hspace} '^' {hspace} '(' {hspace} dimension  {hspace} '×' {hspace} dimension {hspace}')'  {{hspace}+ matrix_attribute}
    ;
```
The grammar is similar to Vector, we need two ```dimension``` to specify the matrix.

We can declare matrix parameters ```A```,```B```,```C``` inside ```where``` block as follows, all of them have dimensions ```n×n```.
```
A: matrix(n, n) : a matrix with real type
B: ℝ^(n × n) : a matrix with real value
C: ℝ^(n × n) sparse : a sparse matrix with real values
D: ℤ^(n × n) : a matrix with integers
E: ℤ^(n × n) index : a matrix of integer indices
```

Indexing in I❤️LA is 1-based. Because the target language may not be, integers in general cannot be used as indices for sequences, vectors, or matrices.
Matrices of integers can be annotated as ``index''
(e.g., `E ∈ ℤ^(n × n) index`),
in which case arithmetic involving `E` is prohibited but
`E` can be used as sequence, matrix, or vector indices
directly, allowing a 0-based language to pass
a sequence of 0-based indices to \IHLA for direct use. 

## Set
Sets are declared as follows.
```
set_type
    = '{' {hspace} ('ℝ'|'ℤ') {hspace} {'×' {hspace} ('ℝ'|'ℤ') {hspace} }'}'
    | '{' {hspace} ('ℝ'|'ℤ') {hspace} '^' {hspace} integer {hspace} '}'
    | '{' {hspace} (/\u211D/ | /\u2124/) {/[\u2070\u00B9\u00B2\u00B3\u2074-\u2079]/} {hspace} '}'    
    ;
```
In addition to ```ℝ``` and ```ℤ```, we also support several unicode strings ```⁰```,```¹```,```²```,```³```,```⁴```,```⁵```,```⁶```,```⁷```,```⁸```,```⁹``` to specify the dimension for the set.

We can declare set parameters ```a```,```b```,```c``` as follows:
```
a: { ℝ × ℝ } : a 2 dimensional set with real type
b: { ℤ^2 }: a 2 dimensional set with integer type
c: { ℤ² } : a 2 dimensional set with integer type
```
## Sequence
We don't have a separate grammatical rule to declare a sequence. Instead we rely on general data types (```Scalar```,```Vector```, ```Matrix```, ```Set``` and ```Function```) and identifiers with subscript to specify a sequence.

The subscript can be any identifier. If two or more sequences in a type declaration are declared using the same subscript, then it means they have the same length or dimension. The dimension of the data type in the sequence can also use the sequence subscript, as in `s_j ∈ ℝ^(n_j)`. In that case, `s_1` is a vector of length `n_1`, `s_2` is a vector of length `n_2`, and so on.

We can declare sequence parameters ```A```,```B```,```C```,```D```,```E`` as follows:
```
A_i: matrix(n, n) : a sequence of matrices
B_i: ℝ^n : a sequence of vector
C_j: scalar : a sequence of scalars
D_k: { ℤ² } : a sequence of sets
E_k: ℤ -> ℤ : a sequence of functions
```

In this example, ```A``` and ```B``` have the same length, and ```D``` and ```E``` have the same length.


## Function
The grammar for function can be found on the [Functions](Functions) and [Builtin Functions](Builtin-Functions) pages.