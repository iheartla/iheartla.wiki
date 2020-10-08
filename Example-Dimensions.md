In this example, we'll show the usage of dimensions in matrix or vector.
```
C = sum_i A_i B_i
D = M + N

where
A_i: scalar
B_i: scalar 
M: ℝ^( h×n )
N: ℝ^( h×n )
```
```A``` and ```B``` are both sequences, since they are defined with the same subscript ```i```, we will check the dimensions in output code.

Similarly, matrix ```M``` and ```N``` have save dimensions ```h×n```, both ```h```and ```n``` are symbols with unknown value, we will check them too.

The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param A  scalar
 * @param B  scalar
 * @param M  ℝ^( h×n )
 * @param N  ℝ^( h×n )
 * @return D
 */
Eigen::MatrixXd myExpression(
    const std::vector<double> & A,
    const std::vector<double> & B,
    const Eigen::MatrixXd & M,
    const Eigen::MatrixXd & N)
{
    const long _dim_0 = A.size();
    const long h = N.rows();
    const long n = N.cols();
    assert( A.size() == _dim_0 );
    assert( B.size() == _dim_0 );
    assert( M.rows() == h );
    assert( M.cols() == n );
    assert( N.rows() == h );
    assert( N.cols() == n );

    double _sum_0 = 0;
    for(int i=0; i<B.size(); i++){
        _sum_0 += A[i] * B[i];
    }
    double C = _sum_0;

    Eigen::MatrixXd D = M + N;

    return D;
}
```
The output Numpy code is as follows.
```Python
def myExpression(A, B, M, N):
    """
    :param :A : scalar
    :param :B : scalar
    :param :M : ℝ^( h×n )
    :param :N : ℝ^( h×n )
    """
    A = np.asarray(A)
    B = np.asarray(B)
    M = np.asarray(M, dtype=np.floating)
    N = np.asarray(N, dtype=np.floating)

    _dim_0 = A.shape[0]
    h = N.shape[0]
    n = N.shape[1]
    assert A.shape == (_dim_0,)
    assert B.shape == (_dim_0,)
    assert M.shape == (h, n)
    assert N.shape == (h, n)

    _sum_0 = 0
    for i in range(len(B)):
        _sum_0 += A[i] * B[i]
    C = _sum_0

    D = M + N

    return D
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
C = \sum_i A_{i} \cdot B_{i}\]
\[
D = M + N
\]

where

\begin{itemize}
\item $A_{i} \in \mathbb{{R}}$
\item $B_{i} \in \mathbb{{R}}$
\item $M \in \mathbb{R}^{ h \times n }$
\item $N \in \mathbb{R}^{ h \times n }$
\end{itemize}

\end{document}
```