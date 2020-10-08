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
/**
 * myExpression
 *
 * @param a  scalar
 * @param T  ℝ ^ 2: vector
 * @param P  ℝ ^ (2×2): a sequence
 * @return H
 */
double myExpression(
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

    Eigen::JacobiSVD<Eigen::MatrixXd> _svd_0(T, Eigen::ComputeThinU | Eigen::ComputeThinV);
    double G = _svd_0.singularValues().sum();

    double H = (P).norm();

    return H;
}
```
The output Numpy code is as follows.
```Python
def myExpression(a, T, P):
    """
    :param :a : scalar
    :param :T : ℝ ^ 2: vector
    :param :P : ℝ ^ (2×2): a sequence
    """
    T = np.asarray(T, dtype=np.floating)
    P = np.asarray(P, dtype=np.floating)

    assert np.ndim(a) == 0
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

    return H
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
b = |a|\]
\[
A = \|T\|_0\]
\[
B = \|T\|_3\]
\[
C = \|T\|_{a}\]
\[
D = \|T\|_\infty\]
\[
E = \|T\|_{P}^{2}\]
\[
F = \|T\|_{P}^{2}\]
\[
G = \|P\|_*\]
\[
H = \|P\|_F
\]

where

\begin{itemize}
\item $a \in \mathbb{{R}}$
\item $T \in \mathbb{R}^{ 2}:$vector
\item $P \in \mathbb{R}^{ 2 \times 2 }:$a sequence
\end{itemize}

\end{document}
```