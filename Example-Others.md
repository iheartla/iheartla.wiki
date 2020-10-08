In this example, we'll show how to use other operators like optimization and integral. We only support Numpy and Latex code now.
```
b = int_[1, 2] ia ∂i

c = int_0^3  int_[1, 2] ia ∂i ∂j

d = argmax_(i ∈ ℝ) 3i+a
s.t.
i > 4
i < 9 

where 

a: scalar
```
The output Numpy code is as follows.
```Python
def myExpression(a):
    """
    :param :a : scalar
    """


    assert np.ndim(a) == 0

    b = quad(lambda i: i * a, 1, 2)[0]

    c = quad(lambda j: quad(lambda i: i * a, 1, 2)[0], 0, 3)[0]

    _cons_0 = ({'type': 'ineq', 'fun': lambda i: i-4},{'type': 'ineq', 'fun': lambda i: 9-i})
    _target_0 = lambda i: -(3 * i[0] + a)
    d = minimize(_target_0, 0, constraints=_cons_0).x[0]

    return d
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
b = \int_{1}^{2} i \cdot a di\]
\[
c = \int_{0}^{3} \int_{1}^{2} i \cdot a di dj\]
\[
\begin{aligned} d = \argmax_{i \in \mathbb{{R}}} \quad & 3 \cdot i + a \\
\textrm{s.t.} \quad &i > 4\\
 & i < 9
\end{aligned}
\]

where

\begin{itemize}
\item $a \in \mathbb{{R}}$
\end{itemize}

\end{document}
```