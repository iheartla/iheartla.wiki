In this example, we'll show how to use the condition statement.
```
Q = A
Q_ii = sum_(j for j != 1 ) Q_ij
where
A: ℝ ^ (3 × 3): a matrix
```
```Q``` is initialized as parameter ```A```.Then we use a conditional summation to specify the diagonal value inside ```Q```.

The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param A  ℝ ^ (3 × 3): a matrix
 * @return Q
 */
Eigen::Matrix<double, 3, 3> myExpression(const Eigen::Matrix<double, 3, 3> & A)
{


    Eigen::Matrix<double, 3, 3> Q = A;

    for( int i=0; i<3; i++){
        double _sum_0 = 0;
        for(int j=0; j<Q.rows(); j++){
            if(j != 1)
                _sum_0 += Q(i, j);
        }
        Q(i, i) = _sum_0;
    }

    return Q;
}
```
The output Numpy code is as follows.
```Python
def myExpression(A):
    """
    :param :A : ℝ ^ (3 × 3): a matrix
    """
    A = np.asarray(A, dtype=np.floating)

    assert A.shape == (3, 3)

    Q = A

    for i in range(3):
        _sum_0 = 0
        for j in range(len(Q)):
            if(j != 1):
                _sum_0 += Q[i][j]
        Q[i][i] = _sum_0

    return Q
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
Q = A\]
\[
Q_{i,i} = \sum_{j != 1} Q_{i,j}
\]

where

\begin{itemize}
\item $A \in \mathbb{R}^{ 3 \times 3 }:$a matrix
\end{itemize}

\end{document}
```