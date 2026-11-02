## Vectors

In the following example, ```a```  is a vector with size ```3``` and ```b``` is a vector with size ```4```.
```
a = (1, 2, 3)
b = (a, 4)
```

Vector elements can be accessed by subscripting, as in `a_i`.
Unicode subscript numbers can also be used, as in `x₁`.
For example, the cross product of `x ∈ ℝ³` and `y ∈ ℝ³`
and can be written `x₂y₃-x₃y₂, x₃y₁-x₁y₃, x₁y₂-x₂y₁`.

Vectors are columns.
Matrix-vector products (e.g., `Bx`) produce a vector.
Vector-matrix products (e.g., `xB`) raise an error.
The transpose of a vector is a row matrix;
a row matrix times a vector produces a scalar,
so that `xᵀx` is equivalent to the dot product `x⋅x`.
Addition with one matrix operand and one vector operand is disallowed.

## Matrices

### Direct definition

You can define matrices directly:

```
L = [2a  0
      3 k+1]
where
a ∈ ℝ
k ∈ ℝ
```

Spaces (not commas) separate elements in matrix declarations. You can also separate rows with `;` instead of newlines.


### Accessing matrix elements

An element of a matrix can be accessed via `M_ij` or `M_i,j` if both `i` and `j` are integer variables.
An element of a matrix in a sequence of matrices can similarly
be accessed via `R_ijk` if `k` is also an integer variable.
Unicode subscript numbers can be used as single-digit literals without the underscore, as in `M₃,₇`
instead of `M_3,7`.
See the page on [identifiers with subscripts](Identifiers-with-Subscripts) for more.

The type of a matrix row or column, accessed
via `M_i,*` or `M_*,i`, is a vector.

### Block matrices

Block matrices contain other matrices as elements:

```
L = [I  M+yxᵀ
     Mᵀ 0]
where
M ∈ ℝ^(m×n)
x ∈ ℝ^n
y ∈ ℝ^m
```

Inside a block matrix, vectors become column matrices.
In this case, `I` is the identity matrix and `0` is the zero matrix. Their dimension subscripts can be omitted in block matrices if they can be unambiguously inferred from other matrices in the row and column. You can explicitly define a 3×3 identity matrix directly via `I₃` or `I_3`. A matrix filled with 0's or 1's can be defined explicitly via `0_n,m` or `1_n,m` or `𝟙_n,m`.
If an I❤️LA program defines or declares a variable named `I`, the identity matrix has been shadowed and cannot be accessed.
An `I` whose size nothing in its block row or column determines is an error ("Can't infer the size of I; write I_n"); unsized `0` and `1` blocks are 1×1.

### Element-wise definition

The following example defines a matrix ```L``` as the element-wise addition of a matrix ```M``` and entries in a vector ```y```:
```
L_ij = M_ij + 7y_i
where
M ∈ ℝ^(m×n)
y ∈ ℝ^m
```

### Conditional definition

We've already seen this in the [QuickStart](QuickStart).
The following example defines an ```n×n``` sparse matrix ```A``` with 1 for elements in a set ```E``` of pairs of integers.
```
A_i,j = { 1 if (i,j) ∈ E
          0 otherwise

where

A: ℝ^(n × n)
n: ℤ
E: {ℤ²} 
```

A type declaration is needed for `A`, even though it is not an input parameter,
because its elements are defined conditionally.
The dimensions of $A$ cannot be determined, since there
may be additional 0's to the right or below e.g., the elements
of `E`.


### Diagonal matrices

The following example defines an ```n×n``` diagonal sparse matrix ```B``` from a vector `v`.
```
B_ii = v_i
where
v ∈ ℝ^n
```

The following example defines a diagonal matrix ```D``` whose diagonal sums over the rows of `A`:
```
D_ii = sum_j A_ij
where
A ∈ ℝ^(n×n) 
```

### Sparse Matrices

I❤️LA automatically creates sparse matrices
for scenarios which could possibly benefit.
I❤️LA's philosophy is to make sensible default choices
to keep from burdening the formula writer,
even if this leads to non-optimal performance.
Matrices are sparse when defined element-wise with a condition,
when any matrix in a block matrix definition is sparse,
when adding or multiplying two sparse matrices,
or when `sparse` is appended to a type declaration.
Otherwise, matrices are dense.

# Grammar

The type declaration grammar can be found in [Data Types](Data-Types). The grammar for vector and matrix definitions and expressions is here.

## Vector

The grammar for defining a vector:
```
vector = '(' {hspace} exp+:expression {{hspace} ',' {hspace} exp+:expression}+ {hspace} ')'
```
The ```expression``` here can be scalar or vector.

## Matrix direct definition

The grammar for defining a block matrix:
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
We use ```space``` or ```,``` to separate different elements in a row and use ```;``` or ```new line``` to separate different rows. First let's see a very simple matrix:
```
A = [a 2; b 3]
where
a: scalar
b: scalar
```
```A``` is defined as a ```2×2``` matrix. The first row contains ```a``` and ```2``` while the second row contains ```b``` and ```3```. Outside a matrix, ```space``` means multiplication while it has different meaning inside a matrix. We have to use ```juxtaposition```, ```⋅```, or parentheses for multiplication inside a matrix. In the following example, ``` B``` is a ```2×1``` matrix, the first row is ```a⋅2``` and the second row is ```b⋅3```.
```
B = [a2; b3]
where
a: scalar
b: scalar
```

## Identity, 0, and 1 matrices
Built-in matrices are defined as follows:
```
number_matrix
    = ('0' | '1') '_' (integer | identifier) {',' (integer | identifier)}
    | ('0' | '1') '_' '(' {hspace}  (integer | identifier) { {hspace} (','|'×') {hspace} (integer | identifier)} {hspace} ')'
    | 'I' '_' (integer | identifier)
    ;
```
0 matrices can only appear inside a block matrix. Here is an example involving a ones matrix and two zeros matrices:
```
B = [A 1_2,2
     0 0_2,2]
where
A: ℝ^(2×2)
```
In the above example, ```1_2,2``` represents a ```2×2``` matrix with ```1```, ```0_2,2``` represents a ```2×2``` matrix with ```0```.
If scalar and matrix are used together inside a block matrix, we lift the scalar to a matrix if we can get a valid dimension. 
The 0 matrix in the bottom left has its dimensions inferred. We do dimension inference based on each row or each column. In the above example, since ```A``` is a ```2×2``` matrix, we know all the elements in the first row should be a matrix with ```2``` rows and all the elements in the first column should be a matrix with ```2``` columns. Similarly, using the dimensions of ```0_2,2``` in the bottom right, we can determine the dimensions of the zero matrix without subscripts (also 2×2). The resulting matrix `B` is ```4×4```.

For identity matrix, we only need one subscript to specify its dimensions. If ```I``` is used without a subscript inside a block matrix, we can also infer the valid dimensions for it. 
```
C = [A I
     0 I_2]
where
A: ℝ^(2×2): a matrix
```
Here ```I_2``` represents a ```2×2``` identity matrix and ```I``` is an identity matrix with unknown dimensions. Based on ```A``` and ```I_2```, we can infer dimensions for ```0``` and ```I``` (2×2 matrices).

### Conditional matrices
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

Sparse matrices use if conditions to specify values. More details on conditions can be found on the [Summations](Summations) page. When defining a sparse matrix, the dimensions have to be specified in a type declaration. In the following example, we declare a ```10×10``` sparse matrix ```G``` and define its content separately. The parameter ```E``` is a set of 2-tuples. If the row and column index are in the set `E`, the value in ```G``` will be the sum of corresponding elements from matrices ```P``` and ```J```. Otherwise, the value is set to ```0```.
```
G_ij = { P_ij + J_ij  if  ( i,j ) ∈ E
         0 otherwise

where

G: ℝ^(10×10)
P: ℝ^(4×4)
J: ℝ^(4×4)
E: { ℤ × ℤ } 
```

More matrix examples can be found on the [[Demos]] page.