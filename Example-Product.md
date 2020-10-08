In this example, we'll show how to use different products.
```
A = <T , P>
B = <T , P>_M
C = M : N
D = M ○ N
E = T × P
F = M ⨂ N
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
/**
 * myExpression
 *
 * @param T  ℝ ^ 3: a vector
 * @param P  ℝ ^ 3: a vector
 * @param M  ℝ ^ (3×3): a matrix
 * @param N  ℝ ^ (3×3): a matrix
 * @return G
 */
double myExpression(
    const Eigen::Matrix<double, 3, 1> & T,
    const Eigen::Matrix<double, 3, 1> & P,
    const Eigen::Matrix<double, 3, 3> & M,
    const Eigen::Matrix<double, 3, 3> & N)
{


    double A = T.dot(P);

    double B = (P).transpose() * (M) * (T);

    double C = (M).cwiseProduct(N).sum();;

    Eigen::Matrix<double, 3, 3> D = (M).cwiseProduct(N);

    Eigen::Matrix<double, 3, 1> E = (T).cross(P);

    Eigen::Matrix<double, 9, 9> _kron_0;
    for( int _i_0=0; _i_0<3; _i_0++){
        for( int _j_0=0; _j_0<3; _j_0++){
            _kron_0.block(_i_0*3,_j_0*3,3,3) = (M)(_i_0, _j_0)*(N);
        }
    }
    Eigen::Matrix<double, 9, 9> F = _kron_0;

    double G = (T).dot(P);

    return G;
}
```
The output Numpy code is as follows.
```Python
def myExpression(T, P, M, N):
    """
    :param :T : ℝ ^ 3: a vector
    :param :P : ℝ ^ 3: a vector
    :param :M : ℝ ^ (3×3): a matrix
    :param :N : ℝ ^ (3×3): a matrix
    """
    T = np.asarray(T, dtype=np.floating)
    P = np.asarray(P, dtype=np.floating)
    M = np.asarray(M, dtype=np.floating)
    N = np.asarray(N, dtype=np.floating)

    assert M.shape == (3, 3)
    assert N.shape == (3, 3)

    A = np.inner(T, P)

    B = (P).T @ (M) @ (T)

    C = np.dot((M).ravel(), (N).ravel())

    D = np.multiply(M, N)

    E = np.cross(T, P)

    F = np.kron(M, N)

    G = np.dot(T, P)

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
A = \langle\ T , P\rangle\]
\[
B = {\langle\ T , P\rangle}_M\]
\[
C = M : N\]
\[
D = M \circ N\]
\[
E = T × P\]
\[
F = M \otimes N\]
\[
G = T \cdot P
\]

where

\begin{itemize}
\item $T \in \mathbb{R}^{ 3}:$a vector
\item $P \in \mathbb{R}^{ 3}:$a vector
\item $M \in \mathbb{R}^{ 3 \times 3 }:$a matrix
\item $N \in \mathbb{R}^{ 3 \times 3 }:$a matrix
\end{itemize}

\end{document}
```