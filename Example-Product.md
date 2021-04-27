In this example, we'll show how to use different products.
```
A = <T , P>
B = <T , P>_M
C = M : N
D = M ∘ N
E = T × P
F = M ⊗ N
G = T ⋅ P

where 
T: ℝ ^ 3: a vector
P: ℝ ^ 3: a vector
M: ℝ ^ (3×3): a matrix
N: ℝ ^ (3×3): a matrix
```
```A``` is the inner product between ```T``` and ```P```, ```B``` has a subscript ```M```, ```C``` is the frobenius product between ```M``` and ```N```, ```D``` is the hadamard product, ```E``` is the cross product, ```F``` is the kronecker product, ```G``` is the dot product

The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    double A;
    double B;
    double C;
    Eigen::Matrix<double, 3, 3> D;
    Eigen::Matrix<double, 3, 1> E;
    Eigen::Matrix<double, 9, 9> F;
    double G;
    myExpressionResultType(const double & A,
               const double & B,
               const double & C,
               const Eigen::Matrix<double, 3, 3> & D,
               const Eigen::Matrix<double, 3, 1> & E,
               const Eigen::Matrix<double, 9, 9> & F,
               const double & G)
    : A(A),
    B(B),
    C(C),
    D(D),
    E(E),
    F(F),
    G(G)
    {}
};

/**
 * myExpression
 *
 * @param T  ℝ ^ 3: a vector
 * @param P  ℝ ^ 3: a vector
 * @param M  ℝ ^ (3×3): a matrix
 * @param N  ℝ ^ (3×3): a matrix
 * @return G
 */
myExpressionResultType myExpression(
    const Eigen::Matrix<double, 3, 1> & T,
    const Eigen::Matrix<double, 3, 1> & P,
    const Eigen::Matrix<double, 3, 3> & M,
    const Eigen::Matrix<double, 3, 3> & N)
{
    double A = (T).dot(P);

    double B = (P).transpose() * (M) * (T);

    double C = (M).cwiseProduct(N).sum();

    Eigen::Matrix<double, 3, 3> D = (M).cwiseProduct(N);

    Eigen::Matrix<double, 3, 1> E = (T).cross(P);

    Eigen::Matrix<double, 9, 9> kron_0;
    for( int i_0=0; i_0<3; i_0++){
        for( int j_0=0; j_0<3; j_0++){
            kron_0.block(i_0*3,j_0*3,3,3) = (M)(i_0, j_0)*(N);
        }
    }
    Eigen::Matrix<double, 9, 9> F = kron_0;

    double G = (T).dot(P);

    return myExpressionResultType(A, B, C, D, E, F, G);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, A, B, C, D, E, F, G):
        self.A = A
        self.B = B
        self.C = C
        self.D = D
        self.E = E
        self.F = F
        self.G = G


def myExpression(T, P, M, N):
    """
    :param :T : ℝ ^ 3: a vector
    :param :P : ℝ ^ 3: a vector
    :param :M : ℝ ^ (3×3): a matrix
    :param :N : ℝ ^ (3×3): a matrix
    """
    T = np.asarray(T, dtype=np.float64)
    P = np.asarray(P, dtype=np.float64)
    M = np.asarray(M, dtype=np.float64)
    N = np.asarray(N, dtype=np.float64)

    assert T.shape == (3,)
    assert P.shape == (3,)
    assert M.shape == (3, 3)
    assert N.shape == (3, 3)

    A = np.inner(T, P)

    B = (P).T @ (M) @ (T)

    C = np.dot((M).ravel(), (N).ravel())

    D = np.multiply(M, N)

    E = np.cross(T, P)

    F = np.kron(M, N)

    G = np.dot((T).ravel(), (P).ravel())

    return myExpressionResultType(A, B, C, D, E, F, G)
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
\mathit{A} & = \langle \mathit{T} , \mathit{P}\rangle \\
\mathit{B} & = {\langle \mathit{T} , \mathit{P}\rangle}_\mathit{M} \\
\mathit{C} & = \mathit{M} : \mathit{N} \\
\mathit{D} & = \mathit{M} \circ \mathit{N} \\
\mathit{E} & = \mathit{T} × \mathit{P} \\
\mathit{F} & = \mathit{M} \otimes \mathit{N} \\
\mathit{G} & = \mathit{T} \cdot \mathit{P} \\
\intertext{where} 
\mathit{T} & \in \mathbb{R}^{ 3} \text{ a vector} \\
\mathit{P} & \in \mathbb{R}^{ 3} \text{ a vector} \\
\mathit{M} & \in \mathbb{R}^{ 3 \times 3 } \text{ a matrix} \\
\mathit{N} & \in \mathbb{R}^{ 3 \times 3 } \text{ a matrix} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```