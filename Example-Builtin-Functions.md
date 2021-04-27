In this example, we'll show how to use builtin functions.
```
from trigonometry: sin,asin,cos,acos,tan,atan,atan2,sinh,asinh,arsinh,cosh,acosh,tanh,atanh,cot,sec,csc

c = sin(a)
d = asinh(a) + arsinh(a)
e = exp(a) sqrt(a) ln(a)
f = atan2(a, b)

where

a: scalar
b: scalar
```
In the first line, we import all the functions in package ```trigonometry```.

The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    double c;
    double d;
    double e;
    double f;
    myExpressionResultType(const double & c,
               const double & d,
               const double & e,
               const double & f)
    : c(c),
    d(d),
    e(e),
    f(f)
    {}
};

/**
 * myExpression
 *
 * @param a  scalar
 * @param b  scalar
 * @return f
 */
myExpressionResultType myExpression(
    const double & a,
    const double & b)
{
    double c = sin(a);

    double d = asinh(a) + asinh(a);

    double e = exp(a) * sqrt(a) * log(a);

    double f = atan2(a, b);

    return myExpressionResultType(c, d, e, f);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, c, d, e, f):
        self.c = c
        self.d = d
        self.e = e
        self.f = f


def myExpression(a, b):
    """
    :param :a : scalar
    :param :b : scalar
    """
    assert np.ndim(a) == 0
    assert np.ndim(b) == 0

    c = np.sin(a)

    d = np.arcsinh(a) + np.arcsinh(a)

    e = np.exp(a) * np.sqrt(a) * np.log(a)

    f = np.arctan2(a, b)

    return myExpressionResultType(c, d, e, f)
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
\text{from trigonometry import sin, asin, cos, acos, tan, atan, atan2, sinh, asinh, arsinh, cosh, acosh, tanh, atanh, cot, sec, csc}\\
\mathit{c} & = sin\left( \mathit{a} \right) \\
\mathit{d} & = asinh\left( \mathit{a} \right) + arsinh\left( \mathit{a} \right) \\
\mathit{e} & = exp\left( \mathit{a} \right)sqrt\left( \mathit{a} \right) \ln{ \mathit{a} } \\
\mathit{f} & = atan2\left( \mathit{a}, \mathit{b} \right) \\
\intertext{where} 
\mathit{a} & \in \mathbb{R} \\
\mathit{b} & \in \mathbb{R} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```