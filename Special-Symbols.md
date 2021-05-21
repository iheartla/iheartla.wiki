We use many Unicode symbols in our grammar. In this way, the typed math looks much closer to conventionally written math.

In our GUI, you can type an ASCII string that will be replaced with the corresponding Unicode character. You may also copy and paste the Unicode symbol directly from this table.

| Symbol | Description                                                | [IDE](http://iheartla.github.io/iheartla)'s ASCII shortcut<br>(applies after hitting space) |
|---:|----                                                            |---| 
|   | juxtaposition of variables with or without spaces (e.g., `Ax` or `A x`) translates to appropriate scalar multiplication or matrix multiplication | |
| = | Assignment (e.g., `a = 1` or conditional equality `A_ij = { 1 if i+1 = j`) | |
| + | Addition | |
| - | Subtraction<br>Minus sign | |
| . | Decimal point in numeric literals (e.g., `0.25` is one quarter) | |
| ÷ | Scalar division | \div |
| ^ | Scalar power (e.g., `3^2` is 9)<br>Matrix power (e.g., `M^2` is algebraically equivalent to `M M`)<br>Superscript for defining set dimensions (e.g., `ℝ^(m×n)` is the set of real-valued m×n matrices) | | 
| / | Scalar division (e.g., `1/2` is 0.5), matrix division from right (e.g., `B/A` is algebraically equivalent to `BA⁻¹`) |  |
| \\ | Matrix division from left (e.g., `A\B` is algebraically equivalent to `A⁻¹B`) |  |
| \| | Absolute value for scalars, determinant for matrices           | |
| (<br>) | Mathematical grouping brackets/parenthesis (e.g., `a(b+c)` or `a^(2b)`| |
| (<br>,<br>) | Vector delimiters, (e.g., `x = (a,b,c)` creates vector in ℝ³) | |
| [<br>;<br>] | Block matrix delimiters, (e.g., `X = [A B;C D]` creates 2×2 block matrix) | |
| {<br>} | Set delimiters, (e.g., `E ∈ {ℤ²}` defines `E` as a set of integer 2-vectors) | |
| _  | Subscript or indexing (e.g., `M_i,j` represents element at ith row and jth column of `M`) | | 
| , | Subscript delimiter (optional if clear from context, `M_ij` is equivalent to `M_i,j`) | |
| \` | Backtick escape character for long variable names (e.g., ``` `abc` ``` represents a single variable named "abc") | |
|  * | Wildcard row or column selector in matrices (e.g., `M\_i,\*` represents ith row of `M`) | |
|  × | Cartesian product (e.g., `ℤ×ℝ` or `ℝ^(m×n)`)<br>cross product for vectors in ℝ³ | \x |
|  π | Mathematical constant Pi (i.e., 3.14159...)                    | \pi |
|  ℝ | Set of real numbers (e.g., translates to `double` in C++)      | \R |
|  ℤ | Integer type (e.g., translates to `int` in C++)                | \Z | 
|  ∘ | Hadamard (element-wise) product operator                       | \had | 
|  ⊗ | Kronecker product operator                                     | \kro |  
|  ⋅ | Dot product operator for vectors (e.g., `u⋅v` for `u∈ℝ⁴` and `v∈ℝ⁴`)<br>Matrix multiplication (e.g., `A⋅B` compatible matrices `A` and `B`)<br>Scalar multiplication (e.g., `4⋅10³` translates to 4000) | \dot | 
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
<br>≠<br>∈<br>∉ |  Binary operator                  | \ne<br>\in<br>\notin<br> |
| 𝟙 | Matrix of all ones (e.g., `𝟙\_m,n ∈ ℝ^(m,n)`                     | \1 | 
| ⁻¹ | Inverse operator                                              | \\^-1 | 
|```⁰```<br>```¹```<br>```²```<br>```³```<br>```⁴```<br>```⁵```<br>```⁶```<br>```⁷```<br>```⁸```<br>```⁹``` | Superscript numbers (e.g., $ℝ²$)<br>Powers (e.g., `a³` is equivalent to `a⋅a⋅a`) |\\^0<br>\\^1<br>\\^2<br>\\^3<br>\\^4<br>\\^5<br>\\^6<br>\\^7<br>\\^8<br>\\^9 |
|```₀```<br>```₁```<br>```₂```<br>```₃```<br>```₄```<br>```₅```<br>```₆```<br>```₇```<br>```₈```<br>```₉``` | Subscript numbers   |\\_0<br>\\_1<br>\\_2<br>\\_3<br>\\_4<br>\\_5<br>\\_6<br>\\_7<br>\\_8<br>\\_9 |

<!--
| ±  | Plus or minus |
-->
