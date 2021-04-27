In this example, we'll show several special expression.
```
b = -2a
c = -a -2
d = -2-a
B = -[2 2; 2 2]-A

C = Pᵀ+Q

where

a: scalar
A: ℝ ^ (2 × 2): a matrix
P: ℝ^2 
Q: ℝ^(1×2)
```
```b```, ```c```, ```d``` show the usage of unary operator. ```b``` will be regarded as a multiplication while ```c``` and ```d``` are both subtraction.

```B``` shows the unary operator on matrix.

```C``` is calculated by ```P``` and ```Q```. The transpose of a vector is a matrix, since ```P``` is a vector, ```Q``` is a matrix with dimensions ```1×2```, ```C``` is also with same dimensions.

The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    double b;
    double c;
    double d;
    Eigen::Matrix<double, 2, 2> B;
    Eigen::Matrix<double, 1, 2> C;
    myExpressionResultType(const double & b,
               const double & c,
               const double & d,
               const Eigen::Matrix<double, 2, 2> & B,
               const Eigen::Matrix<double, 1, 2> & C)
    : b(b),
    c(c),
    d(d),
    B(B),
    C(C)
    {}
};

/**
 * myExpression
 *
 * @param a  scalar
 * @param A  ℝ ^ (2 × 2): a matrix
 * @param P  ℝ^2
 * @param Q  ℝ^(1×2)
 * @return C
 */
myExpressionResultType myExpression(
    const double & a,
    const Eigen::Matrix<double, 2, 2> & A,
    const Eigen::Matrix<double, 2, 1> & P,
    const Eigen::Matrix<double, 1, 2> & Q)
{
    double b = -2 * a;

    double c = -a - 2;

    double d = -2 - a;

    Eigen::Matrix<double, 2, 2> B_0;
    B_0 << 2, 2,
    2, 2;
    Eigen::Matrix<double, 2, 2> B = -B_0 - A;

    Eigen::Matrix<double, 1, 2> C = P.transpose() + Q;

    return myExpressionResultType(b, c, d, B, C);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, b, c, d, B, C):
        self.b = b
        self.c = c
        self.d = d
        self.B = B
        self.C = C


def myExpression(a, A, P, Q):
    """
    :param :a : scalar
    :param :A : ℝ ^ (2 × 2): a matrix
    :param :P : ℝ^2
    :param :Q : ℝ^(1×2)
    """
    A = np.asarray(A, dtype=np.float64)
    P = np.asarray(P, dtype=np.float64)
    Q = np.asarray(Q, dtype=np.float64)

    assert np.ndim(a) == 0
    assert A.shape == (2, 2)
    assert P.shape == (2,)
    assert Q.shape == (1, 2)

    b = -2 * a

    c = -a - 2

    d = -2 - a

    B_0 = np.zeros((2, 2))
    B_0[0] = [2, 2]
    B_0[1] = [2, 2]
    B = -B_0 - A

    C = P.T.reshape(1, 2) + Q

    return myExpressionResultType(b, c, d, B, C)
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
\mathit{b} & = -2\mathit{a} \\
\mathit{c} & = -\mathit{a} - 2 \\
\mathit{d} & = -2 - \mathit{a} \\
\mathit{B} & = -\begin{bmatrix}
2 & 2\\
2 & 2\\
\end{bmatrix} - \mathit{A} \\
\mathit{C} & = {\mathit{P}}^T + \mathit{Q} \\
\intertext{where} 
\mathit{a} & \in \mathbb{R} \\
\mathit{A} & \in \mathbb{R}^{ 2 \times 2 } \text{ a matrix} \\
\mathit{P} & \in \mathbb{R}^{ 2} \\
\mathit{Q} & \in \mathbb{R}^{ 1 \times 2 } \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```