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
struct myExpressionResultType {
    Eigen::Matrix<double, 3, 3> Q;
    myExpressionResultType(const Eigen::Matrix<double, 3, 3> & Q)
    : Q(Q)
    {}
};

/**
 * myExpression
 *
 * @param A  ℝ ^ (3 × 3): a matrix
 * @return Q
 */
myExpressionResultType myExpression(const Eigen::Matrix<double, 3, 3> & A)
{
    Eigen::Matrix<double, 3, 3> Q = A;

    for( int i=1; i<=3; i++){
        double sum_0 = 0;
        for(int j=1; j<=Q.cols(); j++){
            if(j != 1){
                sum_0 += Q(i-1, j-1);
            }
        }
        Q(i-1, i-1) = sum_0;
    }
    return myExpressionResultType(Q);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, Q):
        self.Q = Q


def myExpression(A):
    """
    :param :A : ℝ ^ (3 × 3): a matrix
    """
    A = np.asarray(A, dtype=np.float64)

    assert A.shape == (3, 3)

    Q = A

    for i in range(1, 3+1):
        sum_0 = 0
        for j in range(1, len(Q)+1):
            if(j != 1):
                sum_0 += Q[i-1, j-1]
        Q[i-1][i-1] = sum_0

    return myExpressionResultType(Q)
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
\mathit{Q} & = \mathit{A} \\
\mathit{Q}_{\mathit{i}, \mathit{i}} & = \sum_{\mathit{j} != 1} \mathit{Q}_{\mathit{i}, \mathit{j}} \\
\intertext{where} 
\mathit{A} & \in \mathbb{R}^{ 3 \times 3 } \text{ a matrix} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}

```