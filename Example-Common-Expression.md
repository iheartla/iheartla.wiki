In this example, we'll show several special expression.
```
b = -2a
c = -a -2
d = -2-a
B = -[2 2; 2 2]-A

C = P+Q

where

a: scalar
A: ℝ ^ (2 × 2): a matrix
P: ℝ^2 
Q: ℝ^(2×1)
```
```b```, ```c```, ```d``` show the usage of unary operator. ```b``` will be regarded as a multiplication while ```c``` and ```d``` are both subtraction.

```B``` shows the unary operator on matrix.

```C``` is calculated by ```P``` and ```Q```. Since ```P``` is a vector and ```Q``` is a matrix with dimensions ```2×1```, their types are the same.
The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param a  scalar
 * @param A  ℝ ^ (2 × 2): a matrix
 * @param P  ℝ^2
 * @param Q  ℝ^(2×1)
 * @return C
 */
Eigen::Matrix<double, 2, 1> myExpression(
    const double & a,
    const Eigen::Matrix<double, 2, 2> & A,
    const Eigen::Matrix<double, 2, 1> & P,
    const Eigen::Matrix<double, 2, 1> & Q)
{


    double b = -2 * a;

    double c = -a - 2;

    int d = -2 - a;

    Eigen::Matrix<double, 2, 2> _B_0;
    _B_0 << 2, 2,
    2, 2;
    Eigen::Matrix<double, 2, 2> B = -_B_0 - A;

    Eigen::Matrix<double, 2, 1> C = P + Q;

    return C;
}
```
The output Numpy code is as follows.
```Python
def myExpression(a, A, P, Q):
    """
    :param :a : scalar
    :param :A : ℝ ^ (2 × 2): a matrix
    :param :P : ℝ^2
    :param :Q : ℝ^(2×1)
    """
    A = np.asarray(A, dtype=np.floating)
    P = np.asarray(P, dtype=np.floating)
    Q = np.asarray(Q, dtype=np.floating)

    assert np.ndim(a) == 0
    assert A.shape == (2, 2)
    assert Q.shape == (2, 1)

    b = -2 * a

    c = -a - 2

    d = -2 - a

    _B_0 = np.zeros((2, 2))
    _B_0[0] = [2, 2]
    _B_0[1] = [2, 2]
    B = -_B_0 - A

    C = P + Q

    return C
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
b = -2 \cdot a\]
\[
c = -a - 2\]
\[
d = -2 - a\]
\[
B = -\begin{bmatrix}
2 & 2\\
2 & 2\\
\end{bmatrix} - A\]
\[
C = P + Q
\]

where

\begin{itemize}
\item $a \in \mathbb{{R}}$
\item $A \in \mathbb{R}^{ 2 \times 2 }:$a matrix
\item $P \in \mathbb{R}^{ 2}$
\item $Q \in \mathbb{R}^{ 2 \times 1 }$
\end{itemize}

\end{document}
```