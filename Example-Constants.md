In this example, we'll show the constants used in our language. We only use two constants for now: ```e``` and ```π```
```
b = 1E-7 a
A = π/b

where

a: scalar
```
The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    double b;
    double A;
    myExpressionResultType(const double & b,
               const double & A)
    : b(b),
    A(A)
    {}
};

/**
 * myExpression
 *
 * @param a  scalar
 * @return A
 */
myExpressionResultType myExpression(const double & a)
{
    double b = 1E-7 * a;

    double A = M_PI / double(b);

    return myExpressionResultType(b, A);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, b, A):
        self.b = b
        self.A = A


def myExpression(a):
    """
    :param :a : scalar
    """
    assert np.ndim(a) == 0

    b = 1E-7 * a

    A = np.pi / b

    return myExpressionResultType(b, A)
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
\mathit{b} & = 1E-7\mathit{a} \\
\mathit{A} & = \frac{\pi}{\mathit{b}} \\
\intertext{where} 
\mathit{a} & \in \mathbb{R} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```