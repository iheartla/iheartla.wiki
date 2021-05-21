Get started by entering a simple expression:

```I❤️LA
5+7
```

Unlike directly compiled or interpreted languages which might return `12`, I❤️LA returns a compilable function in the target language for this expression. For example, the MATLAB output is a function (by default called `iheartla`) which computes the input expression and returns the result:

```matlab
function iheartlaResultType = iheartla()
% iheartlaResultType = iheartla()
%
%    5+7
%    
    ret = 5 + 7;
    iheartlaResultType.ret = ret;
end
```

Linear algebra is all about [matrices](https://en.wikipedia.org/wiki/Matrix_(mathematics)). In I❤️LA, matrices can be written out as two-dimensional arrays of numbers, just as they would on the chalkboard:

```I❤️LA
[8 1 6
 3 5 7
 4 9 2]
```

Targeting C++ with [Eigen](https://eigen.tuxfamily.org/), the output `iheartla` function will be:

```cpp
iheartlaResultType iheartla()
{
    Eigen::Matrix<double, 3, 3> ret_0;
    ret_0 << 8, 1, 6,
    3, 5, 7,
    4, 9, 2;
    Eigen::Matrix<double, 3, 3> ret = ret_0;
    return iheartlaResultType(ret);
}
```

Matrices can also be written out on a single line using semicolons `;` to separate rows:

```I❤️LA
[8 1 6; 3 5 7; 4 9 2]
```

Targeting LaTeX, I❤️LA will output:

```latex
\documentclass[12pt]{article}
\usepackage{mathdots}
\usepackage[bb=boondox]{mathalfa}
\usepackage{mathtools}
\usepackage{amssymb}
\usepackage{libertine}
\DeclareMathOperator*{\argmax}{arg\,max}
\DeclareMathOperator*{\argmin}{arg\,min}
\usepackage[paperheight=8in,paperwidth=4in,margin=.3in,heightrounded]{geometry}
\begin{document}

\begin{center}
\resizebox{\textwidth}{!} 
{
\begin{minipage}[c]{\textwidth}
\begin{align*}
 \omit \span \begin{bmatrix}
8 & 1 & 6\\
3 & 5 & 7\\
4 & 9 & 2\\
\end{bmatrix} \\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```

This in turn can be compiled into a beautifully typeset matrix:

[[assets/3x3-matrix.png | width=200px]]

Now let's try assigning some data to a variable. Just like on the chalkboard, variable names are expected (by default) to be a single character, like `A`:

```I❤️LA
A = [  1+0.23
      -7.15
       4⋅10⁷]
```

All variables that appear on the left hand side of an equality assignment `=` show up in the return struct. For example, targeting python, this function _returns_ a type 

```python
class iheartlaResultType:
    def __init__( self, A):
        self.A = A
```

So, in a Python prompt you'd see

```
>>> output = iheartla()
>>> output.A
array([[ 1.23e+00],
       [-7.15e+00],
       [ 4.00e+07]])
```

Functions start to get interesting when arbitrary input can be provided. Let's write a function that takes as input a 3D vector and outputs that vector scaled by 2:

```I❤️LA
given 
A ∈ ℝ³

B = 2 A
```

Here the `given` declaration indicates that `A` is an input variable name and that it is _strictly_ a 3D vector of real numbers. Corresponding compiled function prototypes in C++, Python, and MATLAB are:

```c++
iheartlaResultType iheartla(const Eigen::Matrix<double, 3, 1> & A)
```
```python
def iheartla(A):
```
```matlab
function output = iheartla(A)
```

Just like on the chalkboard, I❤️LA conducts multiplication by juxtaposition `2 A` or `2A`. Matrix multiplication requires no extra symbols:

```I❤️LA
given 
A ∈ ℝ^(3×4)
B ∈ ℝ^(4×5)
C ∈ ℝ^(5×2)

D = ABC
```

I❤️LA code is strongly typed. That means, at compilation time, that the output matrix `D` should be 3×2. For strongly typed targets such as C++, I❤️LA outputs a fixed size matrix:

```cpp
Eigen::Matrix<double, 3, 2> D = A * B * C;
```

Matrix sizes don't have to be known at compile time (that is, they can be dynamically sized). We can compute the transpose of an arbitrary matrix `A` times a _consistently_ sized matrix `B`.

```I❤️LA
given
A ∈ ℝ^(n×m)
B ∈ ℝ^(n×k)

C = AᵀB
```

The output matrix `C` will be m×k.

Let's try writing some buggy code 🐞 and see how I❤️LA can detect math errors. For example, if we try to sum mismatched matrices:

```I❤️LA
given
A ∈ ℝ^(2×m)
B ∈ ℝ^(2×n)

C = A+B
```
We'll get an error:
```
Error on line 5 at column 5. Dimension mismatch. Can't add matrix(2, m) A and matrix(2, n) B. 
C = A+B
    ^
```
That's because `n` is not necessarily equal to `m`. We can fix this with:
```I❤️LA
given
A ∈ ℝ^(2×m)
B ∈ ℝ^(2×m)

C = A+B
```

Matrices are especially powerful for setting up and solving systems of linear equations. Consider a system of equations `Ax = b`. How would you write the solution `x` as an expression of `A` and `b` on the chalkboard? This is also how you'd write it in I❤️LA:

```
given
b ∈ ℝ^n
A ∈ ℝ^(n × n)

x = A⁻¹b
``` 


In computer graphics and geometry processing, [sparse matrices](https://en.wikipedia.org/wiki/Sparse_matrix) are very common. In I❤️LA, filling in a sparse matrix is done via a case-statement. For example, to build a matrix with 2's along the diagonal and implied 0's everywhere else, let's try writing:

```I❤️LA
given
n∈ℤ

D_i,j = { 2 if i = j
          0 otherwise

where
D ∈ ℝ^(n×n)
```

The input to this function is an integer `∈ℤ` number `n` which determines the dimensions of the output matrix `D`. The size `n×n` and type `ℝ` of the output variable `D` is specified in the `where` statements. This is needed because the size `n` does not appear in the case statement definition `D_i,j ...`.

Try deleting the line
```I❤️LA
          0 otherwise
```
Notice that it didn't matter? We're building a sparse matrix, I❤️LA assumes that all untouched entries have implicit zeros so the `0 otherwise` case can be omitted.

Let's try a more complicated example. Suppose we have a set of directed edges stored as index-pairs (i,j) and we'd like to build the sparse [adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix), how could we do that using I❤️LA?

```I❤️LA
given
n ∈ ℤ
E ∈ {ℤ²}

A_ij = { 1 if (i,j) ∈ E

where
A ∈ ℝ^(n × n)
```

We indicate with `E ∈ {ℤ²}` that `E` is a set `{}` where each element is a pair of integers `ℤ²` (alternatively `ℤ×ℤ`). The ij-th entry of `A` gets a value of 1 if the pair `(i,j)` appears in this input set.

Now, let's suppose that the pairs in `E` actually represent _undirected_ edges: so `(i,j) ∈ E` implies node `i` is connected to node `j` _and_ node `j` is connected to node `i`. How could we adapt our code to construct the [symmetric](https://en.wikipedia.org/wiki/Symmetric_matrix) undirected adjacency matrix?

```I❤️LA
given
n ∈ ℤ
E ∈ {ℤ²}

A_ij = { 1 if (i,j) ∈ E
         1 if (j,i) ∈ E

where
A ∈ ℝ^(n × n)
```

Let's take this example further. Using this adjacency matrix, let's compute the [degree](https://en.wikipedia.org/wiki/Degree_(graph_theory)) of the first node in the graph:


```I❤️LA
given 
n ∈ ℤ
E ∈ {ℤ²}

A_ij = { 1 if (i,j) ∈ E
         1 if (j,i) ∈ E
d = ∑_j A_1,j

where
A ∈ ℝ^(n × n)
```
The output `d` will contain the sum of all entries along the first column of the adjacency matrix. Since non-zeros are ones corresponding to edge-neighbors, this reveals the degree of the first vertex.

In I❤️LA, summations can also appear on the right-hand side of assignments. For example, let's use our adjacency matrix to build a
[diagonal matrix containing the degree](https://en.wikipedia.org/wiki/Degree_matrix)
of each node referenced by the edges:

```I❤️LA
given 
n ∈ ℤ
E ∈ {ℤ²}

A_ij = { 1 if (i,j) ∈ E
D_ii = ∑_j A_i,j

where
A ∈ ℝ^(n × n)
```

Only the diagonal entries of `D` are assigned to (row `i` and column `i`), so all other entries are implied to be zero. The output `D` is a [diagonal matrix](https://en.wikipedia.org/wiki/Diagonal_matrix).



# More Small Examples

Multiplying two matrices ```A``` and ```B``` in I❤️LA is as easy as:
```
C = AB

where

A ∈ ℝ^(2 × 3)
B ∈ ℝ^(3 × 2)
``` 

Suppose you want to solve a linear system of equations ```Ax = b``` where ```A``` is an ```n×n``` matrix and ```b``` is an n-vector. You can solve for ```x``` in I❤️LA as follows:
  
```
x = A⁻¹b

where

b ∈ ℝ^n
A ∈ ℝ^(n × n)
``` 

In I❤️LA, to sum each row of a matrix ```A``` and store the result as a sequence of vectors, you could write:
```
x_i = sum_j A_i,j

where

A ∈ ℝ^(n × n)
``` 

The following example defines an ```n×n``` sparse matrix ```A``` with 1 at elements from a set ```E``` of pairs of integers:
```
A_i,j = { 1 if (i,j) ∈ E
          0 otherwise

where

A ∈ ℝ^(n × n)
n ∈ ℤ
E ∈ {ℤ²}
```



# Next steps
[Formula demos](demos) displays many formulas and their I❤️LA implementations side-by-side. You can copy the I❤️LA code directly. The [Gallery](Gallery)  shows more details about each of these formulas, including the papers they come from and the output C++, Python and Latex code.

[Basics](Basics) goes into more details about I❤️LA programs.