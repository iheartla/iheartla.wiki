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
struct myExpressionResultType {
    double C;
    Eigen::MatrixXd D;
    myExpressionResultType(const double & C,
               const Eigen::MatrixXd & D)
    : C(C),
    D(D)
    {}
};

/**
 * myExpression
 *
 * @param A  scalar
 * @param B  scalar
 * @param M  ℝ^( h×n )
 * @param N  ℝ^( h×n )
 * @return D
 */
myExpressionResultType myExpression(
    const std::vector<double> & A,
    const std::vector<double> & B,
    const Eigen::MatrixXd & M,
    const Eigen::MatrixXd & N)
{
    const long dim_0 = A.size();
    const long h = M.rows();
    const long n = M.cols();
    assert( B.size() == dim_0 );
    assert( M.rows() == h );
    assert( N.rows() == h );
    assert( N.cols() == n );

    double sum_0 = 0;
    for(int i=1; i<=A.size(); i++){
        sum_0 += A.at(i-1) * B.at(i-1);
    }
    double C = sum_0;

    Eigen::MatrixXd D = M + N;

    return myExpressionResultType(C, D);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, C, D):
        self.C = C
        self.D = D


def myExpression(A, B, M, N):
    """
    :param :A : scalar
    :param :B : scalar
    :param :M : ℝ^( h×n )
    :param :N : ℝ^( h×n )
    """
    A = np.asarray(A)
    B = np.asarray(B)
    M = np.asarray(M, dtype=np.float64)
    N = np.asarray(N, dtype=np.float64)

    dim_0 = A.shape[0]
    h = M.shape[0]
    n = M.shape[1]
    assert A.shape == (dim_0,)
    assert B.shape == (dim_0,)
    assert M.shape == (h, n)
    assert N.shape == (h, n)

    sum_0 = 0
    for i in range(1, len(A)+1):
        sum_0 += A[i-1] * B[i-1]
    C = sum_0

    D = M + N

    return myExpressionResultType(C, D)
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
\mathit{C} & = \sum_\mathit{i} \mathit{A}_{ \mathit{i} }\mathit{B}_{ \mathit{i} } \\
\mathit{D} & = \mathit{M} + \mathit{N} \\
\intertext{where} 
\mathit{A}_{\mathit{i}} & \in \mathbb{R} \\
\mathit{B}_{\mathit{i}} & \in \mathbb{R} \\
\mathit{M} & \in \mathbb{R}^{ \mathit{h} \times \mathit{n} } \\
\mathit{N} & \in \mathbb{R}^{ \mathit{h} \times \mathit{n} } \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```