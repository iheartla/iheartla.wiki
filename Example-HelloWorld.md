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
#include <Eigen/Core>
#include <Eigen/Dense>
#include <Eigen/Sparse>
#include <iostream>
#include <set>

/**
 * myExpression
 *
 * @param A  matrix(3, 2)
 * @param B  matrix(3, 2)
 * @return C
 */
Eigen::Matrix<double, 3, 2> myExpression(
    const Eigen::Matrix<double, 3, 2> & A,
    const Eigen::Matrix<double, 3, 2> & B)
{
    Eigen::Matrix<double, 3, 2> C = A + B;

    return C;
}


void generateRandomData(Eigen::Matrix<double, 3, 2> & A,
    Eigen::Matrix<double, 3, 2> & B)
{
    A = Eigen::MatrixXd::Random(3, 2);
    B = Eigen::MatrixXd::Random(3, 2);
}


int main(int argc, char *argv[])
{
    Eigen::Matrix<double, 3, 2> A;
    Eigen::Matrix<double, 3, 2> B;
    generateRandomData(A, B);
    Eigen::Matrix<double, 3, 2> func_value = myExpression(A, B);
    std::cout<<"func_value:\n"<<func_value<<std::endl;
    return 0;
}
```

Similar to Eigen, the output Numpy code is as follows.
```Python
import numpy as np
import scipy
import scipy.linalg
from scipy import sparse
from scipy.integrate import quad
from scipy.optimize import minimize


def myExpression(A, B):
    """
    :param :A : matrix(3, 2)
    :param :B : matrix(3, 2)
    """
    A = np.asarray(A, dtype=np.floating)
    B = np.asarray(B, dtype=np.floating)

    assert A.shape == (3, 2)
    assert B.shape == (3, 2)

    C = A + B

    return C


def generateRandomData():
    A = np.random.randn(3, 2)
    B = np.random.randn(3, 2)
    return A, B


if __name__ == '__main__':
    A, B = generateRandomData()
    print("A:", A)
    print("B:", B)
    func_value = myExpression(A, B)
    print("func_value: ", func_value)
```

And here is the Latex ouput.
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
C = A + B
\]

where

\begin{itemize}
\item $A \in \mathbb{R}^{ 3 \times 2 }$
\item $B \in \mathbb{R}^{ 3 \times 2 }$
\end{itemize}

\end{document}
```

