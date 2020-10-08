In this example, we'll show how to use builtin functions.
```
from trigonometry: sin,asin,cos,acos,tan,atan,atan2,sinh,asinh,cosh,acosh,tanh,atanh,cot,sec,csc

b = sin(a)
c = asinh(a) + arsinh(a)
d = exp(a) sqrt(a) ln(a)
e = atan2(a, b)

where

a: scalar
b: scalar
```
In the first line, we import all the functions in package ```trigonometry```.

The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param a  scalar
 * @param b  scalar
 * @return e
 */
double myExpression(
    const double & a,
    const double & b)
{


    double b = sin(a);

    double c = asinh(a) + asinh(a);

    double d = exp(a) * sqrt(a) * log(a);

    double e = atan2(a, b);

    return e;
}
```
The output Numpy code is as follows.
```Python
def myExpression(a, b):
    """
    :param :a : scalar
    :param :b : scalar
    """


    assert np.ndim(a) == 0
    assert np.ndim(b) == 0

    b = np.sin(a)

    c = np.arcsinh(a) + np.arcsinh(a)

    d = np.exp(a) * np.sqrt(a) * np.log(a)

    e = np.arctan2(a, b)

    return e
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
b = sin(a)\]
\[
c = asinh(a) + arsinh(a)\]
\[
d = exp(a) \cdot  \sqrt{a} \cdot  \ln{(a)}\]
\[
e = atan2(a, b)
\]

where

\begin{itemize}
\item $a \in \mathbb{{R}}$
\item $b \in \mathbb{{R}}$
\end{itemize}

\end{document}
```