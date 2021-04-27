The skeleton of a correct input file contains a sequence of statements followed by the keyword ```where``` after which there exist the parameters.

```
C = A + B 

where

A: matrix(3, 2) 
B: matrix(3, 2)
```

Different statement in ```I❤️LA``` should be separated by a line or a semicolon, so are the parameters. When compiling the source code, ```I❤️LA``` will use the file name as the name of the output function. ```I❤️LA``` will wrap all the symbols on the left hand side together and return a struct in C++ or a class object in Python.

For some languages like Python with Numpy, we even create ```a helper function``` that generates corresponding random data as the parameters, thus we can call the output function with those parameters in main function. It will teach the user how to use the function. ```The random data may not satisfy all the constraints, you can run multiple times to generate valid parameters``` For this example, we will provide all the generated code while we will only show the output function for other examples. Since the project is still under development, the generated output may be different in future, please refer to the most recent source code.

The output Eigen code is as follows. The user can directly compile and run the code. It will print the return value of the generated function.
```C++
/*
C = A + B 

where

A: matrix(3, 2) 
B: matrix(3, 2)
*/
#include <Eigen/Core>
#include <Eigen/Dense>
#include <Eigen/Sparse>
#include <iostream>
#include <set>

struct myExpressionResultType {
    Eigen::Matrix<double, 3, 2> C;
    myExpressionResultType(const Eigen::Matrix<double, 3, 2> & C)
    : C(C)
    {}
};

/**
 * myExpression
 *
 * @param A  matrix(3, 2)
 * @param B  matrix(3, 2)
 * @return C
 */
myExpressionResultType myExpression(
    const Eigen::Matrix<double, 3, 2> & A,
    const Eigen::Matrix<double, 3, 2> & B)
{
    Eigen::Matrix<double, 3, 2> C = A + B;

    return myExpressionResultType(C);
}


void generateRandomData(Eigen::Matrix<double, 3, 2> & A,
    Eigen::Matrix<double, 3, 2> & B)
{
    A = Eigen::MatrixXd::Random(3, 2);
    B = Eigen::MatrixXd::Random(3, 2);
}


int main(int argc, char *argv[])
{
    srand((int)time(NULL));
    Eigen::Matrix<double, 3, 2> A;
    Eigen::Matrix<double, 3, 2> B;
    generateRandomData(A, B);
    myExpressionResultType func_value = myExpression(A, B);
    std::cout<<"return value:\n"<<func_value.C<<std::endl;
    return 0;
}
```

Similar to Eigen, the output Numpy code is as follows.
```Python
"""
C = A + B 

where

A: matrix(3, 2) 
B: matrix(3, 2)
"""
import numpy as np
import scipy
import scipy.linalg
from scipy import sparse
from scipy.integrate import quad
from scipy.optimize import minimize


class myExpressionResultType:
    def __init__( self, C):
        self.C = C


def myExpression(A, B):
    """
    :param :A : matrix(3, 2)
    :param :B : matrix(3, 2)
    """
    A = np.asarray(A, dtype=np.float64)
    B = np.asarray(B, dtype=np.float64)

    assert A.shape == (3, 2)
    assert B.shape == (3, 2)

    C = A + B

    return myExpressionResultType(C)


def generateRandomData():
    A = np.random.randn(3, 2)
    B = np.random.randn(3, 2)
    return A, B


if __name__ == '__main__':
    A, B = generateRandomData()
    print("A:", A)
    print("B:", B)
    func_value = myExpression(A, B)
    print("return value: ", func_value.C)
```

And here is the Latex ouput.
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
\mathit{C} & = \mathit{A} + \mathit{B} \\
\intertext{where} 
\mathit{A} & \in \mathbb{R}^{ 3 \times 2 } \\
\mathit{B} & \in \mathbb{R}^{ 3 \times 2 } \\
\\
\end{align*}
\end{minipage}
}
\end{center}

\end{document}
```

