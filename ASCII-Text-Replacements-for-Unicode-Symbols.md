We use many Unicode symbols in our grammar. In this way, the typed math looks much closer to conventionally written math.

In our GUI, you can type an ASCII string that will be replaced with the corresponding Unicode character. You may also copy and paste the Unicode symbol directly from this table.

| Symbol | Description                                                | Our GUI's ASCII shortcut<br>(applies after hitting space) |
|---:|----                                                            |---| 
| = | Assignment (e.g., `a = 1` or conditional equality `A_ij = { 1 if i+1 = j`) | |
| + | Addition | |
| - | Subtraction | |
| \| | Absolute value for scalars, determinant for matrices           | |
| (<br>,<br>) | Vector delimiters, (e.g., `x = (a,b,c)` creates vector in ℝ³) | |
| [<br>;<br>] | Block matrix delimiters, (e.g., `X = [A B;C D]` creates 2×2 block matrix) | |
| _  | subscript or indexing (e.g., `M_i,j` represents element at ith row and jth column of `M`) | | 
| \` | Backtick escape character for long variable names (e.g., ``` `abc` ``` represents a single variable named "abc") | |
|  * | Wildcard row or column selector in matrices (e.g., `M\_i,\*` represents ith row of `M`) | |
|  × | Cartesian product (e.g., ℤ×ℝ), cross product for vectors in ℝ³ | \x |
|  π | Mathematical constant Pi (i.e., 3.14159...)                    | \pi |
|  ℝ | Set of real numbers (e.g., translates to `double` in C++)      | \R |
|  ℤ | Integer type (e.g., translates to `int` in C++)                | \Z | 
|  ∘ | Hadamard (element-wise) product operator                       | \had | 
|  ⊗ | Kronecker product operator                                     | \kro |  
|  ⋅ | Dot product operator                                           | \dot | 
| ⟨<br>⟩| Inner product operator                                         | \linner \rinner |
| √  | Square root operator (e.g., `a√bc` represents "`a` times (square root of `b`) times `c`)" | \sqrt|
|  ∑ | Summation operator                                             | \sum |  
|  ‖ | Norm operator (e.g., `‖v‖` computes the 2-norm of `v`)         | \dbl |  
|  ∫ | Integral operator                                              | \int | 
|  ∂ | Derivative operator                                            | \par | 
|  ᵀ | Matrix transpose operator                                      | \T | 
|  ∅ | Empty set (e.g., `f : ∅ → ℝ` is a function with no parameters returning a real number) | \emp | 
|  → | Mapping within function definitions (e.g., `f : ℝ→ℤ` defines "f maps from real numbers to integers") | \arr |
|  ∞ | Infinite (e.g., `‖A‖\_∞` represents the infinite norm of `A`)   | \inf |
| ≤<br>≥ | less/greater than or equal to                              | \le<br>\ge|
<br>≠<br>∈<br>∉<br>÷ |  Binary operator                  | \le \ge \nplus \ne \in \notin \div |
| 𝟙 | Matrix of all ones (e.g., `𝟙\_m,n ∈ ℝ^(m,n)`                     | \1 | 
| ⁻¹ | Inverse operator                                              | \\^-1 | 
|```⁰```<br>```¹```<br>```²```<br>```³```<br>```⁴```<br>```⁵```<br>```⁶```<br>```⁷```<br>```⁸```<br>```⁹``` | Superscript numbers |\\^0 \\^1 \\^2 \\^3 \\^4 \\^5 \\^6 \\^7 \\^8 \\^9 |
|```₀```<br>```₁```<br>```₂```<br>```₃```<br>```₄```<br>```₅```<br>```₆```<br>```₇```<br>```₈```<br>```₉``` | Subscript numbers   | \\_0 \\_1 \\_2 \\_3 \\_4 \\_5 \\_6 \\_7 \\_8 \\_9 |

<!--
| ±  | Plus or minus |
-->
