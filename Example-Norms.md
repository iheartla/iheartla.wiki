In this example, we'll show how to use different norms and the output code for them .
```
b = |a|
A = ||T||_0
B = ||T||_3
C = ||T||_a
D = ||T||_∞
E = ||T||^2_P
F = ||T||_P^2
G = ||P||_*
H = ||P||_F

where 

a: scalar
T: ℝ ^ 2: vector
P: ℝ ^ (2×2): a sequence
```
```b``` is the absolute value of parameter ```a```.

```A```,```B```,```C```,```D``` show different norms for vector ```T```. ```E``` and ```F``` show the subscript and superscript at the same time.

```G``` and ```H``` are the nuclear and frobenius norm of matrix ```P```.

The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    double b;
    double A;
    double B;
    double C;
    double D;
    double E;
    double F;
    double G;
    double H;
    myExpressionResultType(const double & b,
               const double & A,
               const double & B,
               const double & C,
               const double & D,
               const double & E,
               const double & F,
               const double & G,
               const double & H)
    : b(b),
    A(A),
    B(B),
    C(C),
    D(D),
    E(E),
    F(F),
    G(G),
    H(H)
    {}
};

/**
 * myExpression
 *
 * @param a  scalar
 * @param T  ℝ ^ 2: vector
 * @param P  ℝ ^ (2×2): a sequence
 * @return H
 */
myExpressionResultType myExpression(
    const double & a,
    const Eigen::Matrix<double, 2, 1> & T,
    const Eigen::Matrix<double, 2, 2> & P)
{
    double b = abs(a);

    double A = (T).array().count();

    double B = (T).lpNorm<3>();

    double C = pow((T).cwiseAbs().array().pow(a).sum(), 1.0/a);;

    double D = (T).lpNorm<Eigen::Infinity>();

    double E = pow(sqrt((T).transpose()*P*(T)), 2);

    double F = pow(sqrt((T).transpose()*P*(T)), 2);

    Eigen::JacobiSVD<Eigen::MatrixXd> svd_0(T, Eigen::ComputeThinU | Eigen::ComputeThinV);
    double G = svd_0.singularValues().sum();

    double H = (P).norm();

    return myExpressionResultType(b, A, B, C, D, E, F, G, H);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, b, A, B, C, D, E, F, G, H):
        self.b = b
        self.A = A
        self.B = B
        self.C = C
        self.D = D
        self.E = E
        self.F = F
        self.G = G
        self.H = H


def myExpression(a, T, P):
    """
    :param :a : scalar
    :param :T : ℝ ^ 2: vector
    :param :P : ℝ ^ (2×2): a sequence
    """
    T = np.asarray(T, dtype=np.float64)
    P = np.asarray(P, dtype=np.float64)

    assert np.ndim(a) == 0
    assert T.shape == (2,)
    assert P.shape == (2, 2)

    b = np.absolute(a)

    A = np.linalg.norm(T, 0)

    B = np.linalg.norm(T, 3)

    C = np.linalg.norm(T, a)

    D = np.linalg.norm(T, np.inf)

    E = np.power(np.sqrt((T).T @ P @ (T)), 2)

    F = np.power(np.sqrt((T).T @ P @ (T)), 2)

    G = np.linalg.norm(P, 'nuc')

    H = np.linalg.norm(P, 'fro')

    return myExpressionResultType(b, A, B, C, D, E, F, G, H)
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
\mathit{b} & = |\mathit{a}| \\
\mathit{A} & = \|\mathit{T}\|_0 \\
\mathit{B} & = \|\mathit{T}\|_3 \\
\mathit{C} & = \|\mathit{T}\|_{\mathit{a}} \\
\mathit{D} & = \|\mathit{T}\|_\infty \\
\mathit{E} & = {\|\mathit{T}\|_{\mathit{P}}}^{2} \\
\mathit{F} & = {\|\mathit{T}\|_{\mathit{P}}}^{2} \\
\mathit{G} & = \|\mathit{P}\|_* \\
\mathit{H} & = \|\mathit{P}\|_F \\
\intertext{where} 
\mathit{a} & \in \mathbb{R} \\
\mathit{T} & \in \mathbb{R}^{ 2} \text{ vector} \\
\mathit{P} & \in \mathbb{R}^{ 2 \times 2 } \text{ a sequence} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```