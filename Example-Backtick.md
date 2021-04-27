In this example, we'll show how to use identifier with backticks.

```
A = `!@#$%` `ΦΧΨΩΥΣΠΞΘΔΓ`
B = `if` `return` `while`
C = sum_`j_i` `Energy`_`j_i`

where 

`!@#$%`:scalar
`ΦΧΨΩΥΣΠΞΘΔΓ`:scalar
`if`:scalar
`return`:scalar
`while`:scalar
`Energy`_`index`: ℝ ^ (2 × 2): a sequence
```

We have three statement here. ```A``` is the multiplication of two scalar parameters. These variables show that backtick can wrap any special symbols, unicode language characters and math symbols.

```B``` is computed with three variables. Since these strings may be the keywords in output languages, we need to convert the names to valid ones.

The final statement shows backtick can be used as a subscript.

The output Eigen code is as follows.
```C++
struct myExpressionResultType {
    double A;
    double B;
    Eigen::Matrix<double, 2, 2> C;
    myExpressionResultType(const double & A,
               const double & B,
               const Eigen::Matrix<double, 2, 2> & C)
    : A(A),
    B(B),
    C(C)
    {}
};

/**
 * myExpression
 *
 * @param _exclamation_markcommercial_atnumber_signdollar_signpercent_sign scalar
 * @param ΦΧΨΩΥΣΠΞΘΔΓ scalar
 * @param _if scalar
 * @param _return scalar
 * @param _while scalar
 * @param Energy  ℝ ^ (2 × 2): a sequence
 * @return C
 */
myExpressionResultType myExpression(
    const double & _exclamation_markcommercial_atnumber_signdollar_signpercent_sign,
    const double & ΦΧΨΩΥΣΠΞΘΔΓ,
    const double & _if,
    const double & _return,
    const double & _while,
    const std::vector<Eigen::Matrix<double, 2, 2>> & Energy)
{
    const long dim_0 = Energy.size();
    double A = _exclamation_markcommercial_atnumber_signdollar_signpercent_sign * ΦΧΨΩΥΣΠΞΘΔΓ;

    double B = _if * _return * _while;

    Eigen::MatrixXd sum_0 = Eigen::MatrixXd::Zero(2, 2);
    for(int _j_i_=1; _j_i_<=Energy.size(); _j_i_++){
        sum_0 += Energy.at(_j_i_-1);
    }
    Eigen::Matrix<double, 2, 2> C = sum_0;

    return myExpressionResultType(A, B, C);
}
```
The output Numpy code is as follows.
```Python
class myExpressionResultType:
    def __init__( self, A, B, C):
        self.A = A
        self.B = B
        self.C = C


def myExpression(_exclamation_markcommercial_atnumber_signdollar_signpercent_sign, ΦΧΨΩΥΣΠΞΘΔΓ, _if, _return, _while, Energy):
    """
    :param :_exclamation_markcommercial_atnumber_signdollar_signpercent_sign :scalar
    :param :ΦΧΨΩΥΣΠΞΘΔΓ :scalar
    :param :_if :scalar
    :param :_return :scalar
    :param :_while :scalar
    :param :Energy : ℝ ^ (2 × 2): a sequence
    """
    Energy = np.asarray(Energy, dtype=np.float64)

    dim_0 = Energy.shape[0]
    assert np.ndim(_exclamation_markcommercial_atnumber_signdollar_signpercent_sign) == 0
    assert np.ndim(ΦΧΨΩΥΣΠΞΘΔΓ) == 0
    assert np.ndim(_if) == 0
    assert np.ndim(_return) == 0
    assert np.ndim(_while) == 0
    assert Energy.shape == (dim_0, 2, 2)

    A = _exclamation_markcommercial_atnumber_signdollar_signpercent_sign * ΦΧΨΩΥΣΠΞΘΔΓ

    B = _if * _return * _while

    sum_0 = np.zeros((2, 2))
    for j_i in range(1, len(Energy)+1):
        sum_0 += Energy[j_i-1]
    C = sum_0

    return myExpressionResultType(A, B, C)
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
\mathit{A} & = \mathit{!@\#\$\%}\mathit{ΦΧΨΩΥΣΠΞΘΔΓ} \\
\mathit{B} & = \mathit{if}\mathit{return}\mathit{while} \\
\mathit{C} & = \sum_\mathit{j\_i} \mathit{Energy}_{ \mathit{j\_i} } \\
\intertext{where} 
\mathit{!@\#\$\%} & \in \mathbb{R} \\
\mathit{ΦΧΨΩΥΣΠΞΘΔΓ} & \in \mathbb{R} \\
\mathit{if} & \in \mathbb{R} \\
\mathit{return} & \in \mathbb{R} \\
\mathit{while} & \in \mathbb{R} \\
\mathit{Energy}_{\mathit{index}} & \in \mathbb{R}^{ 2 \times 2 } \text{ a sequence} \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```