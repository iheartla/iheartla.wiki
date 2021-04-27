In this example, we'll show how to define and use functions .
```
A = Pf(P+f(f(P⋅P))P)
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
struct myExpressionResultType {
    Eigen::Matrix<double, 2, 2> A;
    Eigen::Matrix<double, 2, 2> B;
    myExpressionResultType(const Eigen::Matrix<double, 2, 2> & A,
               const Eigen::Matrix<double, 2, 2> & B)
    : A(A),
    B(B)
    {}
};

/**
 * myExpression
 *
 * @param P  ℝ ^ (2 × 2): a matrix 
 * @param f  ℝ^(2 × 2) -> ℝ^(2 × 2): a function
 * @param g  {} -> ℝ^(2 × 2): a function with no parameters
 * @param h  scalar, scalar -> ℝ^(2 × 2): a function
 * @return B
 */
myExpressionResultType myExpression(
    const Eigen::Matrix<double, 2, 2> & P,
    const std::function<Eigen::Matrix<double, 2, 2>(Eigen::Matrix<double, 2, 2>)> & f,
    const std::function<Eigen::Matrix<double, 2, 2>()> & g,
    const std::function<Eigen::Matrix<double, 2, 2>(double, double)> & h)
{
    Eigen::Matrix<double, 2, 2> A = P * f(P + f(f(P * P)) * P);

    Eigen::Matrix<double, 2, 2> B = P * g() * h(2, 3);

    return myExpressionResultType(A, B);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, A, B):
        self.A = A
        self.B = B


def myExpression(P, f, g, h):
    """
    :param :P : ℝ ^ (2 × 2): a matrix 
    :param :f : ℝ^(2 × 2) -> ℝ^(2 × 2): a function
    :param :g : {} -> ℝ^(2 × 2): a function with no parameters
    :param :h : scalar, scalar -> ℝ^(2 × 2): a function
    """
    P = np.asarray(P, dtype=np.float64)

    assert P.shape == (2, 2)

    A = P @ f(P + f(f(P @ P)) @ P)

    B = P @ g() @ h(2, 3)

    return myExpressionResultType(A, B)
```
Here is the Latex ouput.
```Latex
\documentclass[12pt]{article}
\usepackage{mathdots}
\usepackage[bb=boondox]{mathalfa}
\usepackage{mathtools}
\usepackage{amssymb}
\usepackage{ctex}
\setmainfont{Linux Libertine O}
\DeclareMathOperator*{\argmax}{arg\,max}
\DeclareMathOperator*{\argmin}{arg\,min}
\usepackage[paperheight=8in,paperwidth=4in,margin=.3in,heightrounded]{geometry}
\begin{document}

\begin{center}
\resizebox{\textwidth}{!} 
{
\begin{minipage}[c]{\textwidth}
\begin{align*}
\mathit{A} & = \mathit{P}\mathit{f}\left( \mathit{P} + \mathit{f}\left( \mathit{f}\left( \mathit{P} \cdot \mathit{P} \right) \right)\mathit{P} \right) \\
\mathit{B} & = \mathit{P}\mathit{g}\left(  \right)\mathit{h}\left( 2,3 \right) \\
\intertext{where} 
\mathit{P} & \in \mathbb{R}^{ 2 \times 2 } \text{ a matrix } \\
\mathit{f} & \in \mathbb{R}^{ 2 \times 2 }\rightarrow \mathbb{R}^{ 2 \times 2 } \text{ a function} \\
\mathit{g} & \in \{\}\rightarrow \mathbb{R}^{ 2 \times 2 } \text{ a function with no parameters} \\
\mathit{h} & \in \mathbb{R},\mathbb{R}\rightarrow \mathbb{R}^{ 2 \times 2 } \text{ a function} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```