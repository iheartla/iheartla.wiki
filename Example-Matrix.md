In this example, we'll show how to use matrix.
```
A = [a 2; b 3]^T
B = [P ; Q]
C = [P+Q P-Q]
D = [P 1_10,10; 0 0_10,10]
E = [P 1
     0 I_2]

G_ij = { P_ij + Q_ij  if  ( i , j ) ∈ S
P_ij  Q_ij  if  ( i , j ) ∈ W

where

a: scalar
b: scalar
P: ℝ ^ (10 × 10): a matrix
Q: ℝ ^ (10 × 10): a matrix
G: ℝ ^ (10 × 10): a matrix
S: { ℤ × ℤ }
W: { ℤ × ℤ }
```
```A``` is the transpose of a general matrix

```B``` and ```C``` are both block matrices, we show a single identifier and an expression as the element inside the matrix.

```D``` shows the number matrix and dimension inference.

```E``` involves an identity matrix.

```G``` is defined as a sparse matrix with dimensions ```10×10```.

The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    Eigen::Matrix<double, 2, 2> A;
    Eigen::Matrix<double, 20, 10> B;
    Eigen::Matrix<double, 10, 20> C;
    Eigen::Matrix<double, 20, 20> D;
    Eigen::Matrix<double, 12, 12> E;
    Eigen::SparseMatrix<double> G;
    myExpressionResultType(const Eigen::Matrix<double, 2, 2> & A,
               const Eigen::Matrix<double, 20, 10> & B,
               const Eigen::Matrix<double, 10, 20> & C,
               const Eigen::Matrix<double, 20, 20> & D,
               const Eigen::Matrix<double, 12, 12> & E,
               const Eigen::SparseMatrix<double> & G)
    : A(A),
    B(B),
    C(C),
    D(D),
    E(E),
    G(G)
    {}
};

/**
 * myExpression
 *
 * @param a  scalar
 * @param b  scalar
 * @param P  ℝ ^ (10 × 10): a matrix
 * @param Q  ℝ ^ (10 × 10): a matrix
 * @param S  { ℤ × ℤ }
 * @param W  { ℤ × ℤ }
 * @return G
 */
myExpressionResultType myExpression(
    const double & a,
    const double & b,
    const Eigen::Matrix<double, 10, 10> & P,
    const Eigen::Matrix<double, 10, 10> & Q,
    const std::set<std::tuple< int, int > > & S,
    const std::set<std::tuple< int, int > > & W)
{
    Eigen::Matrix<double, 2, 2> A_0;
    A_0 << a, 2,
    b, 3;
    Eigen::Matrix<double, 2, 2> A = A_0.transpose();

    Eigen::Matrix<double, 20, 10> B_0;
    B_0 << P,
    Q;
    Eigen::Matrix<double, 20, 10> B = B_0;

    Eigen::Matrix<double, 10, 20> C_0;
    C_0 << P + Q, P - Q;
    Eigen::Matrix<double, 10, 20> C = C_0;

    Eigen::Matrix<double, 20, 20> D_0;
    D_0 << P, Eigen::MatrixXd::Ones(10, 10),
    Eigen::MatrixXd::Zero(10, 10), Eigen::MatrixXd::Zero(10, 10);
    Eigen::Matrix<double, 20, 20> D = D_0;

    Eigen::Matrix<double, 12, 12> E_0;
    E_0 << P, Eigen::MatrixXd::Ones(10, 2),
    Eigen::MatrixXd::Zero(2, 10), Eigen::MatrixXd::Identity(2, 2);
    Eigen::Matrix<double, 12, 12> E = E_0;

    Eigen::SparseMatrix<double> G(10, 10);
    std::vector<Eigen::Triplet<double> > tripletList_G;
    for( int i=1; i<=10; i++){
        for( int j=1; j<=10; j++){
            if(W.find(std::tuple< int, int >(i, j)) != W.end()){
                tripletList_G.push_back(Eigen::Triplet<double>(i-1, j-1, P(i-1, j-1) * Q(i-1, j-1)));
            }
            if(S.find(std::tuple< int, int >(i, j)) != S.end()){
                tripletList_G.push_back(Eigen::Triplet<double>(i-1, j-1, P(i-1, j-1) + Q(i-1, j-1)));
            }
        }
    }
    G.setFromTriplets(tripletList_G.begin(), tripletList_G.end());

    return myExpressionResultType(A, B, C, D, E, G);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, A, B, C, D, E, G):
        self.A = A
        self.B = B
        self.C = C
        self.D = D
        self.E = E
        self.G = G


def myExpression(a, b, P, Q, S, W):
    """
    :param :a : scalar
    :param :b : scalar
    :param :P : ℝ ^ (10 × 10): a matrix
    :param :Q : ℝ ^ (10 × 10): a matrix
    :param :S : { ℤ × ℤ }
    :param :W : { ℤ × ℤ }
    """
    P = np.asarray(P, dtype=np.float64)
    Q = np.asarray(Q, dtype=np.float64)

    assert np.ndim(a) == 0
    assert np.ndim(b) == 0
    assert P.shape == (10, 10)
    assert Q.shape == (10, 10)
    assert isinstance(S, list) and len(S) > 0
    assert len(S[0]) == 2
    assert isinstance(W, list) and len(W) > 0
    assert len(W[0]) == 2

    A_0 = np.zeros((2, 2))
    A_0[0] = [a, 2]
    A_0[1] = [b, 3]
    A = A_0.T

    B_0 = np.vstack((P, Q))
    B = B_0

    C_0 = np.hstack((P + Q, P - Q))
    C = C_0

    D_0 = np.block([[P, np.ones((10, 10))], [np.zeros((10, 10)), np.zeros((10, 10))]])
    D = D_0

    E_0 = np.block([[P, np.ones((10, 2))], [np.zeros((2, 10)), np.identity(2)]])
    E = E_0

    Gij_0 = []
    Gvals_0 = []
    for i in range(1, 10+1):
        for j in range(1, 10+1):
            if (i, j) in W:
                Gij_0.append((i-1, j-1))
                Gvals_0.append(P[i-1, j-1] * Q[i-1, j-1])
            if (i, j) in S:
                Gij_0.append((i-1, j-1))
                Gvals_0.append(P[i-1, j-1] + Q[i-1, j-1])
    sparse_0 = scipy.sparse.coo_matrix((Gvals_0, np.asarray(Gij_0).T), shape=(10, 10))
    G = sparse_0

    return myExpressionResultType(A, B, C, D, E, G)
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
\mathit{A} & = {\begin{bmatrix}
\mathit{a} & 2\\
\mathit{b} & 3\\
\end{bmatrix}}^T \\
\mathit{B} & = \begin{bmatrix}
\mathit{P}\\
\mathit{Q}\\
\end{bmatrix} \\
\mathit{C} & = \begin{bmatrix}
\mathit{P} + \mathit{Q} & \mathit{P} - \mathit{Q}\\
\end{bmatrix} \\
\mathit{D} & = \begin{bmatrix}
\mathit{P} & \mathbb{ 1 }_{ 10,10 }\\
0 & \mathbb{ 0 }_{ 10,10 }\\
\end{bmatrix} \\
\mathit{E} & = \begin{bmatrix}
\mathit{P} & 1\\
0 & I_{ 2 }\\
\end{bmatrix} \\
\mathit{G}_{\mathit{i}, \mathit{j}} & = \begin{cases} \mathit{P}_{\mathit{i}, \mathit{j}}\mathit{Q}_{\mathit{i}, \mathit{j}} & \text{if }  \left( \mathit{i}, \mathit{j} \right) \in \mathit{W}  \\\mathit{P}_{\mathit{i}, \mathit{j}} + \mathit{Q}_{\mathit{i}, \mathit{j}} & \text{if }  \left( \mathit{i}, \mathit{j} \right) \in \mathit{S}  \\ \end{cases}  \\
\intertext{where} 
\mathit{a} & \in \mathbb{R} \\
\mathit{b} & \in \mathbb{R} \\
\mathit{P} & \in \mathbb{R}^{ 10 \times 10 } \text{ a matrix} \\
\mathit{Q} & \in \mathbb{R}^{ 10 \times 10 } \text{ a matrix} \\
\mathit{G} & \in \mathbb{R}^{ 10 \times 10 } \text{ a matrix} \\
\mathit{S} & \in \{\mathbb{Z} \times \mathbb{Z}\} \\
\mathit{W} & \in \{\mathbb{Z} \times \mathbb{Z}\} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```