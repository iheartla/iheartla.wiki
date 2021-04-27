In this example, we'll show how to use subscripts. 
```
C_i = A_i
D = sum_j A_j
E = sum_i (A_i + B_i)
F = sum_i A_i sum_j w_j
T_ij = P_ij P_ij

Q = P
Q_ii = sum_(j for j ≠ i ) Q_ij

where

A_i: ℝ ^ (2 × 2): a sequence
B_i: ℝ ^ (2 × 2): a sequence
w_j: scalar: a sequence 
P: ℝ ^ (2 × 2): a matrix
```
In the where block, we have 4 parameters, ```A``` and ```B``` are both sequence of matrix, since they use the same subscript ```i```, we will check the dimension in output language. Parameter ```w``` is a sequence of scalar, ```P``` is a matrix.

The first statement defines a new sequence ```C``` which is just a copy of ```A```.

```D``` is defined as the summation over all the value in ```A```. We use a different subscript ```j``` here.

```E``` is another summation, since the dimension of ```A``` and ```B``` are the same, the summation is valid. We use parenthesis to wrap the addition.

```F``` is calculated with nested summations. The expression for the first summation is the multiplication of the element in ```A``` with the result of second summation ```sum_j w_j```.

```T``` shows the quick way to specify the elements inside a matrix. 

```Q``` is initialized as ```P```. Then we change the diagonal value in ```Q``` by a summation with if conditions.


The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    std::vector<Eigen::Matrix<double, 2, 2>> C;
    Eigen::Matrix<double, 2, 2> D;
    Eigen::Matrix<double, 2, 2> E;
    Eigen::Matrix<double, 2, 2> F;
    Eigen::Matrix<double, 2, 2> T;
    Eigen::Matrix<double, 2, 2> Q;
    myExpressionResultType(const std::vector<Eigen::Matrix<double, 2, 2>> & C,
               const Eigen::Matrix<double, 2, 2> & D,
               const Eigen::Matrix<double, 2, 2> & E,
               const Eigen::Matrix<double, 2, 2> & F,
               const Eigen::Matrix<double, 2, 2> & T,
               const Eigen::Matrix<double, 2, 2> & Q)
    : C(C),
    D(D),
    E(E),
    F(F),
    T(T),
    Q(Q)
    {}
};

/**
 * myExpression
 *
 * @param A  ℝ ^ (2 × 2): a sequence
 * @param B  ℝ ^ (2 × 2): a sequence
 * @param w  scalar: a sequence 
 * @param P  ℝ ^ (2 × 2): a matrix
 * @return Q
 */
myExpressionResultType myExpression(
    const std::vector<Eigen::Matrix<double, 2, 2>> & A,
    const std::vector<Eigen::Matrix<double, 2, 2>> & B,
    const std::vector<double> & w,
    const Eigen::Matrix<double, 2, 2> & P)
{
    const long dim_0 = w.size();
    const long dim_1 = A.size();
    assert( B.size() == dim_1 );

    std::vector<Eigen::Matrix<double, 2, 2>> C(dim_1);
    for( int i=1; i<=dim_1; i++){
        C.at(i-1) = A.at(i-1);
    }

    Eigen::MatrixXd sum_0 = Eigen::MatrixXd::Zero(2, 2);
    for(int j=1; j<=A.size(); j++){
        sum_0 += A.at(j-1);
    }
    Eigen::Matrix<double, 2, 2> D = sum_0;

    Eigen::MatrixXd sum_1 = Eigen::MatrixXd::Zero(2, 2);
    for(int i=1; i<=A.size(); i++){
        sum_1 += (A.at(i-1) + B.at(i-1));
    }
    Eigen::Matrix<double, 2, 2> E = sum_1;

    Eigen::MatrixXd sum_2 = Eigen::MatrixXd::Zero(2, 2);
    for(int i=1; i<=A.size(); i++){
        double sum_3 = 0;
        for(int j=1; j<=w.size(); j++){
            sum_3 += w.at(j-1);
        }
        sum_2 += A.at(i-1) * sum_3;
    }
    Eigen::Matrix<double, 2, 2> F = sum_2;

    Eigen::MatrixXd T = Eigen::MatrixXd::Zero(2, 2);
    for( int i=1; i<=2; i++){
        for( int j=1; j<=2; j++){
            T(i-1, j-1) = P(i-1, j-1) * P(i-1, j-1);;
        }
    }

    Eigen::Matrix<double, 2, 2> Q = P;

    for( int i=1; i<=2; i++){
        double sum_4 = 0;
        for(int j=1; j<=Q.cols(); j++){
            if(j != i){
                sum_4 += Q(i-1, j-1);
            }
        }
        Q(i-1, i-1) = sum_4;
    }
    return myExpressionResultType(C, D, E, F, T, Q);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, C, D, E, F, T, Q):
        self.C = C
        self.D = D
        self.E = E
        self.F = F
        self.T = T
        self.Q = Q


def myExpression(A, B, w, P):
    """
    :param :A : ℝ ^ (2 × 2): a sequence
    :param :B : ℝ ^ (2 × 2): a sequence
    :param :w : scalar: a sequence 
    :param :P : ℝ ^ (2 × 2): a matrix
    """
    A = np.asarray(A, dtype=np.float64)
    B = np.asarray(B, dtype=np.float64)
    w = np.asarray(w)
    P = np.asarray(P, dtype=np.float64)

    dim_0 = w.shape[0]
    dim_1 = A.shape[0]
    assert A.shape == (dim_1, 2, 2)
    assert B.shape == (dim_1, 2, 2)
    assert w.shape == (dim_0,)
    assert P.shape == (2, 2)

    C = np.zeros((dim_1, 2, 2))
    for i in range(1, dim_1+1):
        C[i-1] = A[i-1]

    sum_0 = np.zeros((2, 2))
    for j in range(1, len(A)+1):
        sum_0 += A[j-1]
    D = sum_0

    sum_1 = np.zeros((2, 2))
    for i in range(1, len(A)+1):
        sum_1 += (A[i-1] + B[i-1])
    E = sum_1

    sum_2 = np.zeros((2, 2))
    for i in range(1, len(A)+1):
        sum_3 = 0
        for j in range(1, len(w)+1):
            sum_3 += w[j-1]
        sum_2 += A[i-1] * sum_3
    F = sum_2

    T = np.zeros((2, 2))
    for i in range(1, 2+1):
        for j in range(1, 2+1):
            T[i-1][j-1] = P[i-1, j-1] * P[i-1, j-1]

    Q = P

    for i in range(1, 2+1):
        sum_4 = 0
        for j in range(1, len(Q)+1):
            if(j != i):
                sum_4 += Q[i-1, j-1]
        Q[i-1][i-1] = sum_4

    return myExpressionResultType(C, D, E, F, T, Q)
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
\mathit{C}_{ \mathit{i} } & = \mathit{A}_{ \mathit{i} } \\
\mathit{D} & = \sum_\mathit{j} \mathit{A}_{ \mathit{j} } \\
\mathit{E} & = \sum_\mathit{i} \left( \mathit{A}_{ \mathit{i} } + \mathit{B}_{ \mathit{i} } \right) \\
\mathit{F} & = \sum_\mathit{i} \mathit{A}_{ \mathit{i} }\sum_\mathit{j} \mathit{w}_{ \mathit{j} } \\
\mathit{T}_{\mathit{i},\mathit{j}} & = \mathit{P}_{\mathit{i}, \mathit{j}}\mathit{P}_{\mathit{i}, \mathit{j}} \\
\mathit{Q} & = \mathit{P} \\
\mathit{Q}_{\mathit{i}, \mathit{i}} & = \sum_{\mathit{j} ≠ \mathit{i}} \mathit{Q}_{\mathit{i}, \mathit{j}} \\
\intertext{where} 
\mathit{A}_{\mathit{i}} & \in \mathbb{R}^{ 2 \times 2 } \text{ a sequence} \\
\mathit{B}_{\mathit{i}} & \in \mathbb{R}^{ 2 \times 2 } \text{ a sequence} \\
\mathit{w}_{\mathit{j}} & \in \mathbb{R} \text{ a sequence } \\
\mathit{P} & \in \mathbb{R}^{ 2 \times 2 } \text{ a matrix} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```