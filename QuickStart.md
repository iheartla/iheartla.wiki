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

This in turn can be compiled into beautifully typeset matrix:

[[assets/3x3-matrix.png | width=200px]]



## Previous QuickStart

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