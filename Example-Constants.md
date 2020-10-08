In this example, we'll show the constants used in our language. We only use two constants for now: ```e``` and ```π```
```
b = 1e-7 a
A = π/b

where

a: scalar
```
The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param a  scalar
 * @return A
 */
double myExpression(const double & a)
{

    double b = 1e-7 * a;

    double A = M_PI / b;

    return A;
}
```
The output Numpy code is as follows.
```Python
def myExpression(a):
    """
    :param :a : scalar
    """
    assert np.ndim(a) == 0

    b = 1e-7 * a

    A = np.pi / b

    return A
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
b = 1e-7 \cdot a\]
\[
A = \frac{\pi}{b}
\]

where

\begin{itemize}
\item $a \in \mathbb{{R}}$
\end{itemize}

\end{document}
```