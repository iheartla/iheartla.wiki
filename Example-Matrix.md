In this example, we'll show how to use matrix.
```
A = [a 2; b 3]^T
B = [P ; Q]
C = [P+Q P-Q]
D = [P 1_2,2; 0 0_2,2]
E = [P 3
     2 I_2]

G_ij = { P_ij + Q_ij  if  ( i , j ) ∈ S
P_ij  Q_ij  if  ( i , j ) ∈ T
0 otherwise
is 10  × 10

where

a: scalar
b: scalar
P: ℝ ^ (2 × 2): a matrix
Q: ℝ ^ (2 × 2): a matrix
S: { ℤ × ℤ }
T: { ℤ × ℤ }
```
```A``` is the transpose of a general matrix

```B``` and ```C``` are both block matrices, we show a single identifier and an expression as the element inside the matrix.

```D``` shows the number matrix and dimension inference.

```E``` involves an identity matrix.

```G``` is defined as a sparse matrix with dimensions ```10×10```.

The output Eigen code is as follows.
```C++
/**
 * myExpression
 *
 * @param a  scalar
 * @param b  scalar
 * @param P  ℝ ^ (2 × 2): a matrix
 * @param Q  ℝ ^ (2 × 2): a matrix
 * @param S  { ℤ × ℤ }
 * @param T  { ℤ × ℤ }
 * @return G
 */
Eigen::SparseMatrix<double> myExpression(
    const double & a,
    const double & b,
    const Eigen::Matrix<double, 2, 2> & P,
    const Eigen::Matrix<double, 2, 2> & Q,
    const std::set<std::tuple< int, int > > & S,
    const std::set<std::tuple< int, int > > & T)
{


    Eigen::Matrix<double, 2, 2> _A_0;
    _A_0 << a, 2,
    b, 3;
    Eigen::Matrix<double, 2, 2> A = _A_0.transpose();

    Eigen::Matrix<double, 4, 2> _B_0;
    _B_0 << P,
    Q;
    Eigen::Matrix<double, 4, 2> B = _B_0;

    Eigen::Matrix<double, 2, 4> _C_0;
    _C_0 << P + Q, P - Q;
    Eigen::Matrix<double, 2, 4> C = _C_0;

    Eigen::Matrix<double, 4, 4> _D_0;
    _D_0 << P, Eigen::MatrixXd::Ones(2, 2),
    Eigen::MatrixXd::Zero(2, 2), Eigen::MatrixXd::Zero(2, 2);
    Eigen::Matrix<double, 4, 4> D = _D_0;

    Eigen::Matrix<double, 4, 4> _E_0;
    _E_0 << P, 3 * Eigen::MatrixXd::Ones(2, 2),
    2 * Eigen::MatrixXd::Ones(2, 2), Eigen::MatrixXd::Identity(2, 2);
    Eigen::Matrix<double, 4, 4> E = _E_0;

    Eigen::SparseMatrix<double> G(10, 10);
    std::vector<Eigen::Triplet<double> > tripletList_G;
    for( int i=0; i<10; i++){
        for( int j=0; j<10; j++){
            if(T.find(std::tuple< int, int >(i, j)) != T.end()){
                tripletList_G.push_back(Eigen::Triplet<double>(i, j, P(i, j) * Q(i, j)));
            }
            if(S.find(std::tuple< int, int >(i, j)) != S.end()){
                tripletList_G.push_back(Eigen::Triplet<double>(i, j, P(i, j) + Q(i, j)));
            }
        }
    }
    G.setFromTriplets(tripletList_G.begin(), tripletList_G.end());


    return G;
}
```
The output Numpy code is as follows.
```Python
def myExpression(a, b, P, Q, S, T):
    """
    :param :a : scalar
    :param :b : scalar
    :param :P : ℝ ^ (2 × 2): a matrix
    :param :Q : ℝ ^ (2 × 2): a matrix
    :param :S : { ℤ × ℤ }
    :param :T : { ℤ × ℤ }
    """
    P = np.asarray(P, dtype=np.floating)
    Q = np.asarray(Q, dtype=np.floating)

    assert np.ndim(a) == 0
    assert np.ndim(b) == 0
    assert P.shape == (2, 2)
    assert Q.shape == (2, 2)
    assert isinstance(S, list) and len(S) > 0
    assert len(S[0]) == 2
    assert isinstance(T, list) and len(T) > 0
    assert len(T[0]) == 2

    _A_0 = np.zeros((2, 2))
    _A_0[0] = [a, 2]
    _A_0[1] = [b, 3]
    A = _A_0.T

    _B_0 = np.vstack((P, Q))
    B = _B_0

    _C_0 = np.hstack((P + Q, P - Q))
    C = _C_0

    _D_0 = np.block([[P, np.ones((2, 2))], [np.zeros((2, 2)), np.zeros((2, 2))]])
    D = _D_0

    _E_0 = np.block([[P, 3 * np.ones((2, 2))], [2 * np.ones((2, 2)), np.identity(2)]])
    E = _E_0

    _Gij_0 = []
    _Gvals_0 = []
    for i in range(10):
        for j in range(10):
            if (i, j) in T:
                _Gij_0.append((i, j))
                _Gvals_0.append(P[i][j] * Q[i][j])
            if (i, j) in S:
                _Gij_0.append((i, j))
                _Gvals_0.append(P[i][j] + Q[i][j])
    _sparse_0 = scipy.sparse.coo_matrix((_Gvals_0, np.asarray(_Gij_0).T), shape=(10, 10))
    G = _sparse_0

    return G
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
A = \begin{bmatrix}
a & 2\\
b & 3\\
\end{bmatrix}^T\]
\[
B = \begin{bmatrix}
P\\
Q\\
\end{bmatrix}\]
\[
C = \begin{bmatrix}
P + Q & P - Q\\
\end{bmatrix}\]
\[
D = \begin{bmatrix}
P & \mathbb{ 1 }_{ 2,2 }\\
0 & \mathbb{ 0 }_{ 2,2 }\\
\end{bmatrix}\]
\[
E = \begin{bmatrix}
P & 3\\
2 & I_{ 2 }\\
\end{bmatrix}\]
\[
G_{i,j} = \begin{cases} P_{i,j} \cdot Q_{i,j} & \text{if}  (i, j) \in T  \\P_{i,j} + Q_{i,j} & \text{if}  (i, j) \in S  \\ \end{cases} 
\]

where

\begin{itemize}
\item $a \in \mathbb{{R}}$
\item $b \in \mathbb{{R}}$
\item $P \in \mathbb{R}^{ 2 \times 2 }:$a matrix
\item $Q \in \mathbb{R}^{ 2 \times 2 }:$a matrix
\item $S \in \mathbb{Z} \times \mathbb{Z}$
\item $T \in \mathbb{Z} \times \mathbb{Z}$
\end{itemize}

\end{document}
```