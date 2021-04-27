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
class myExpressionResultType:
    def __init__( self, b, c, d):
        self.b = b
        self.c = c
        self.d = d


def myExpression(a):
    """
    :param :a : scalar
    """
    assert np.ndim(a) == 0

    b = quad(lambda i: i * a, 1, 2)[0]

    c = quad(lambda j: quad(lambda i: i * a, 1, 2)[0], 0, 3)[0]

    cons_0 = ({'type': 'ineq', 'fun': lambda i: i-4},{'type': 'ineq', 'fun': lambda i: 9-i})
    target_0 = lambda i: -(3 * i[0] + a)
    d = minimize(target_0, 0, constraints=cons_0).x[0]

    return myExpressionResultType(b, c, d)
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
\mathit{b} & = \int_{1}^{2} \mathit{i}\mathit{a} d\mathit{i} \\
\mathit{c} & = \int_{0}^{3} \int_{1}^{2} \mathit{i}\mathit{a} d\mathit{i} d\mathit{j} \\
\begin{aligned} \mathit{d} = \argmax_{\mathit{i} \in \mathbb{R}} \quad & 3\mathit{i} + \mathit{a} \\
\textrm{s.t.} \quad &\mathit{i} > 4\\
 & \mathit{i} < 9
\end{aligned} \\
\intertext{where} 
\mathit{a} & \in \mathbb{R} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}

```