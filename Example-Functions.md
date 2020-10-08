In this example, we'll show how to define and use functions .
```
A = Pf(P+f(f(P*P))P)
B = P g() h(2, 3)

where 

P: ℝ ^ (2 × 2): a matrix 
f: ℝ^(2 × 2) -> ℝ^(2 × 2): a function
g: {} -> ℝ^(2 × 2): a function with no parameters
h: scalar, scalar -> ℝ^(2 × 2): a function
```
Functions ```f```,```g``` and ```h``` all return a ```2×2```matrix. ```f``` takes a ```2×2```matrix as parameter, ```g``` requires no parameters and ```h``` takes two scalar parameters.

The first statement shows a nested function call.

The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param P  ℝ ^ (2 × 2): a matrix 
 * @param f  ℝ^(2 × 2) -> ℝ^(2 × 2): a function
 * @param g  {} -> ℝ^(2 × 2): a function with no parameters
 * @param h  scalar, scalar -> ℝ^(2 × 2): a function
 * @return B
 */
Eigen::Matrix<double, 2, 2> myExpression(
    const Eigen::Matrix<double, 2, 2> & P,
    const std::function<Eigen::Matrix<double, 2, 2>(Eigen::Matrix<double, 2, 2>)> & f,
    const std::function<Eigen::Matrix<double, 2, 2>()> & g,
    const std::function<Eigen::Matrix<double, 2, 2>(double, double)> & h)
{


    Eigen::Matrix<double, 2, 2> A = P * f(P + f(f(P * P)) * P);

    Eigen::Matrix<double, 2, 2> B = P * g() * h(2, 3);

    return B;
}
```
The output Numpy code is as follows.
```Python
def myExpression(P, f, g, h):
    """
    :param :P : ℝ ^ (2 × 2): a matrix 
    :param :f : ℝ^(2 × 2) -> ℝ^(2 × 2): a function
    :param :g : {} -> ℝ^(2 × 2): a function with no parameters
    :param :h : scalar, scalar -> ℝ^(2 × 2): a function
    """
    P = np.asarray(P, dtype=np.floating)

    assert P.shape == (2, 2)

    A = P @ f(P + f(f(P @ P)) @ P)

    B = P @ g() @ h(2, 3)

    return B
```
Here is the Latex ouput.
```Latex
\documentclass[12pt]{article}
\usepackage{mathdots}
\usepackage[bb=boondox]{mathalfa}
\usepackage{mathtools}
\usepackage{amssymb}
\DeclareMathOperator*{\argmax}{arg\,max}
\DeclareMathOperator*{\argmin}{arg\,min}
\begin{document}
\[
A = P \cdot f(P + f(f(P \cdot P)) \cdot P)\]
\[
B = P \cdot g() \cdot h(2,3)
\]

where

\begin{itemize}
\item $P \in \mathbb{R}^{ 2 \times 2 }:$a matrix 
\item $f \in \mathbb{R}^{ 2 \times 2 }\rightarrow \mathbb{R}^{ 2 \times 2 }:$a function
\item $g \in \{\}\rightarrow \mathbb{R}^{ 2 \times 2 }:$a function with no parameters
\item $h \in \mathbb{{R}},\mathbb{{R}}\rightarrow \mathbb{R}^{ 2 \times 2 }:$a function
\end{itemize}

\end{document}
```