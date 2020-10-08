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
/**
 * myExpression
 *
 * @param A  ℝ ^ (2 × 2): a sequence
 * @param B  ℝ ^ (2 × 2): a sequence
 * @param w  scalar: a sequence 
 * @param P  ℝ ^ (2 × 2): a matrix
 * @return Q
 */
Eigen::Matrix<double, 2, 2> myExpression(
    const std::vector<Eigen::Matrix<double, 2, 2>> & A,
    const std::vector<Eigen::Matrix<double, 2, 2>> & B,
    const std::vector<double> & w,
    const Eigen::Matrix<double, 2, 2> & P)
{
    const long _dim_0 = w.size();
    const long _dim_1 = A.size();
    assert( A.size() == _dim_1 );
    assert( B.size() == _dim_1 );
    assert( w.size() == _dim_0 );

    std::vector<Eigen::Matrix<double, 2, 2>> C(_dim_1);
    for( int i=0; i<_dim_1; i++){
        C[i] = A[i];
    }


    Eigen::MatrixXd _sum_0 = Eigen::MatrixXd::Zero(2, 2);
    for(int j=0; j<A.size(); j++){
        _sum_0 += A[j];
    }
    Eigen::Matrix<double, 2, 2> D = _sum_0;

    Eigen::MatrixXd _sum_1 = Eigen::MatrixXd::Zero(2, 2);
    for(int i=0; i<B.size(); i++){
        _sum_1 += (A[i] + B[i]);
    }
    Eigen::Matrix<double, 2, 2> E = _sum_1;

    Eigen::MatrixXd _sum_2 = Eigen::MatrixXd::Zero(2, 2);
    for(int i=0; i<A.size(); i++){
        double _sum_3 = 0;
        for(int j=0; j<w.size(); j++){
            _sum_3 += w[j];
        }
        _sum_2 += A[i] * _sum_3;
    }
    Eigen::Matrix<double, 2, 2> F = _sum_2;

    Eigen::MatrixXd T = Eigen::MatrixXd::Zero(2, 2);
    for( int i=0; i<2; i++){
        for( int j=0; j<2; j++){
            T(i, j) = P(i, j) * P(i, j);;
        }
    }


    Eigen::Matrix<double, 2, 2> Q = P;

    for( int i=0; i<2; i++){
        double _sum_4 = 0;
        for(int j=0; j<Q.rows(); j++){
            if(j != i)
                _sum_4 += Q(i, j);
        }
        Q(i, i) = _sum_4;
    }

    return Q;
}
```
The output Numpy code is as follows.
```Python
def myExpression(A, B, w, P):
    """
    :param :A : ℝ ^ (2 × 2): a sequence
    :param :B : ℝ ^ (2 × 2): a sequence
    :param :w : scalar: a sequence 
    :param :P : ℝ ^ (2 × 2): a matrix
    """
    A = np.asarray(A, dtype=np.floating)
    B = np.asarray(B, dtype=np.floating)
    w = np.asarray(w)
    P = np.asarray(P, dtype=np.floating)

    _dim_0 = w.shape[0]
    _dim_1 = A.shape[0]
    assert A.shape == (_dim_1, 2, 2)
    assert B.shape == (_dim_1, 2, 2)
    assert w.shape == (_dim_0,)
    assert P.shape == (2, 2)

    C = np.zeros((_dim_1, 2, 2))
    for i in range(_dim_1):
        C[i] = A[i]

    _sum_0 = np.zeros((2, 2))
    for j in range(len(A)):
        _sum_0 += A[j]
    D = _sum_0

    _sum_1 = np.zeros((2, 2))
    for i in range(len(B)):
        _sum_1 += (A[i] + B[i])
    E = _sum_1

    _sum_2 = np.zeros((2, 2))
    for i in range(len(A)):
        _sum_3 = 0
        for j in range(len(w)):
            _sum_3 += w[j]
        _sum_2 += A[i] * _sum_3
    F = _sum_2

    T = np.zeros((2, 2))
    for i in range(2):
        for j in range(2):
            T[i][j] = P[i][j] * P[i][j]

    Q = P

    for i in range(2):
        _sum_4 = 0
        for j in range(len(Q)):
            if(j != i):
                _sum_4 += Q[i][j]
        Q[i][i] = _sum_4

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
C_{i} = A_{i}\]
\[
D = \sum_j A_{j}\]
\[
E = \sum_i (A_{i} + B_{i})\]
\[
F = \sum_i A_{i} \cdot \sum_j w_{j}\]
\[
T_{i,j} = P_{i,j} \cdot P_{i,j}\]
\[
Q = P\]
\[
Q_{i,i} = \sum_{j != i} Q_{i,j}
\]

where

\begin{itemize}
\item $A_{i} \in \mathbb{R}^{ 2 \times 2 }:$a sequence
\item $B_{i} \in \mathbb{R}^{ 2 \times 2 }:$a sequence
\item $w_{j} \in \mathbb{{R}}:$a sequence 
\item $P \in \mathbb{R}^{ 2 \times 2 }:$a matrix
\end{itemize}

\end{document}
```