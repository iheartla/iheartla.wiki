Here we list all the keywords and symbols used in the I❤️LA grammar.

## Keywords

Keywords are special pure-ASCII text words without spaces:

| Keywords   | Description |   
|--- |---| 
|```where```, ```given```|Separate parameters block and statements|
|```index```  | Index type specification  | 
|```if```  | If conditions in sparse matrix or summation  |   
|```otherwise```  | Sparse matrix definition  |   
| ```sparse``` | Attributes for matrix type  |   
| ```exp```, ```log```, ```ln``` | Builtin math functions  |   
|```from```, ```as```| Import directives (`sin as s from trigonometry`) |   
|```min```, ```max```, ```argmin```, ```argmax```, ```s.t.```, ```subject to```  | Definition for optimization; `min`/`max` are also functions | 
|```for```| Set builders and filtered summations (`{x_i for i ∈ S if …}`) |
|```and```, ```or```| Combine conditions |
|```tuple```, ```sequence```| Builtin functions returning several values / extending a sequence of sets |
|```EdgeMesh```, ```FaceMesh```, ```CellMesh```, ```VertexSet```, ```EdgeSet```, ```FaceSet```, ```CellSet```, ```CellularSet``` (first letters may be lower case) | [Mesh](Mesh-Modules) types and element-set conversions |
|```vertices```, ```edges```, ```faces```| Element attributes in declarations (`i ∈ ℤ vertices`) |
|```sin```, ```cos```, ..., ```trace```, ```svd```, ... | [Builtin functions](Builtin-Functions) (after an import) |

A name may begin with a word keyword (e.g., `sumd`, `expd` are ordinary names).


## Special Symbols

We use many Unicode symbols in our grammar. In this way, the typed math looks much closer to conventionally written math.

In our [IDE](http://iheartla.github.io/iheartla), you can type an ASCII string that will be replaced with the corresponding Unicode character. You may also copy and paste the Unicode symbol directly from this table.

| Symbol | Description                                                | [IDE](http://iheartla.github.io/iheartla)'s ASCII shortcut<br>(applies after hitting space) |
|---:|----                                                            |---| 
|   | juxtaposition of variables with or without spaces (e.g., `Ax` or `A x`) translates to appropriate scalar multiplication or matrix multiplication | |
| = | Assignment (e.g., `a = 1` or conditional equality `A_ij = { 1 if i+1 = j`) | |
| + | Addition | |
| - | Subtraction<br>Minus sign | |
| ÷ | Scalar division | \div |
| += | Accumulation (e.g., `L_i,j += { 1 if (i,j) ∈ F` adds to `L`; with no earlier definition of `L`, it defines it) | |
| / | Scalar division, real also for integers (e.g., `1/2` is 0.5, and `i/j` is 3.5 for `i` = 7 and `j` = 2) <!-- , matrix division from right (e.g., `B/A` is algebraically equivalent to `BA⁻¹`) --> |  |
| \\ | Matrix division from left (e.g., `A\B` is algebraically equivalent to `A⁻¹B`) |  |
| ⁻¹ | Inverse operator                                              | \\^-1 | 
| ^ | Scalar power (e.g., `3^2` is 9)<br>Matrix power (e.g., `M^2` is algebraically equivalent to `M M`)<br>Superscript for defining set dimensions (e.g., `ℝ^(m×n)` is the set of real-valued m×n matrices) | | 
| . | Decimal point in numeric literals (e.g., `0.25` is one quarter) | |
|  × | Cartesian product (e.g., `ℤ×ℝ` or `ℝ^(m×n)`)<br>cross product for vectors in ℝ³ | \x |
|  ∘ | Hadamard (element-wise) product operator                       | \had | 
|  ⊗ | Kronecker product operator                                     | \kro |  
|  ⋅ | Dot product operator for vectors (e.g., `u⋅v` for `u∈ℝ⁴` and `v∈ℝ⁴`)<br>Matrix multiplication (e.g., `A⋅B` compatible matrices `A` and `B`)<br>Scalar multiplication (e.g., `4⋅10³` translates to 4000) | \dot | 
| : | Frobenius inner product for matrices | | 
| ⟨<br>,<br>⟩| Inner product for vectors (e.g., `⟨u,v⟩` is equivalent to `u⋅v`  | \linner<br>\rinner | 
| (<br>) | Mathematical grouping brackets/parenthesis (e.g., `a(b+c)` or `a^(2b)`| |
| (<br>,<br>) | Vector delimiters, (e.g., `x = (a,b,c)` creates vector in ℝ³) | |
| [<br>;<br>] | Block matrix delimiters, (e.g., `X = [A B;C D]` creates 2×2 block matrix) | |
| {<br>} | Set delimiters, (e.g., `E ∈ {ℤ²}` defines `E` as a set of integer 2-vectors) | |
| _  | Subscript or indexing (e.g., `M_i,j` represents element at ith row and jth column of `M`) | | 
| , | Subscript delimiter (optional if clear from context, `M_ij` is equivalent to `M_i,j`) | |
|```₀```<br>```₁```<br>```₂```<br>```₃```<br>```₄```<br>```₅```<br>```₆```<br>```₇```<br>```₈```<br>```₉``` | Subscript numbers   |\\_0<br>\\_1<br>\\_2<br>\\_3<br>\\_4<br>\\_5<br>\\_6<br>\\_7<br>\\_8<br>\\_9 |
|```⁰```<br>```¹```<br>```²```<br>```³```<br>```⁴```<br>```⁵```<br>```⁶```<br>```⁷```<br>```⁸```<br>```⁹``` | Superscript numbers (e.g., `ℝ²`)<br>Powers (e.g., `a³` is equivalent to `a⋅a⋅a`) |\\^0<br>\\^1<br>\\^2<br>\\^3<br>\\^4<br>\\^5<br>\\^6<br>\\^7<br>\\^8<br>\\^9 |
| \` | Backtick escape character for long variable names or variable names containing otherwise special symbols (e.g., ``` `abc` ``` represents a single variable named "abc" and ``` `a_1` ``` is a variable named "a_1"). ``` `$…$` ``` holds LaTeX that is typeset verbatim | |
|  * | Wildcard row or column selector in matrices (e.g., `M_i,*` represents ith row of `M`)<br>Nuclear norm of matrix (e.g., `‖M‖_*`) | |
|  π | Mathematical constant Pi (i.e., 3.14159...)                    | \pi |
|  e | Euler's number (i.e., 2.71828...), after `e from trigonometry` | |
|  # | Size (e.g., `#a` is the length of a vector, sequence or set, `#A` is a matrix's `(rows, cols)`, and `x ∈ ℝ^(#a)` has `a`'s length) | |
|  ℝ | Set of real numbers (e.g., translates to `double` in C++)      | \R |
|  ℤ | Integer type (e.g., translates to `int` in C++)                | \Z | 
| √  | Square root operator (e.g., `a√bc` represents "`a` times (square root of `b`) times `c`)" | \sqrt|
|  ∑ | Summation operator                                             | \sum |  
| \| | Absolute value for scalars<br>Determinant for matrices           | |
|  ‖ | Norm operator (e.g., `‖v‖` computes the 2-norm of `v`)         | \dbl |  
|  ∫ | Integral operator (`∫_0^1 f 𝕕t`)                               | \int | 
|  ∂ | Partial derivative (`∂f/∂x`, `∂²f/∂x²`); see [Derivatives](Derivatives) | \par | 
|  𝕕 | Total derivative (`𝕕f/𝕕x`) and the variable of integration (`𝕕t`) | | 
|  ∇<br>Δ | Gradient, divergence (`∇⋅v`), Laplacian; typeset only | \nabla | 
|  ⁺ | Pseudo-inverse (`A⁺`) | | 
|  ∪<br>∩ | Set union and intersection; `∪_i U_i` is a union over an index | | 
|  ⊂ | Subset, in declarations (`U ⊂ V`) | | 
|  ∀<br>\| | Set builders (`{x ∀ x ∈ S if …}`, `{i \| i ∈ S, i > 2}`) | | 
|  ⎡<br>⎦ | Alternative block-matrix delimiters | | 
|  ½ ⅓ ¼ … | Unicode fractions | \1/2, \1/3, … | 
|  ₐ ₑ ₒ ₓ ₕ ₖ ₗ ₘ ₙ ₚ ₛ ₜ ᵢ ⱼ | Subscript letters (`xᵢ`) | \_a, \_i, … | 
|  ᵀ | Matrix transpose operator                                      | \T | 
|  ∅ | Empty set (e.g., `f : ∅ → ℝ` is a function with no parameters returning a real number) | \emp | 
|  → | Mapping within function definitions (e.g., `f : ℝ→ℤ` defines "f maps from real numbers to integers") | \arr |
|  ∞ | Infinite (e.g., `‖A‖\_∞` represents the infinite norm of `A`)   | \inf |
| ≤<br>≥ | less/greater than or equal to                              | \le<br>\ge|
| <br>≠<br>∈<br>∉ |  Binary operator                  | \ne<br>\in<br>\notin<br> |
| 𝟙 | Matrix of all ones (e.g., `𝟙\_m,n ∈ ℝ^(m,n)`                     | \1 | 

<!--
| ±  | Plus or minus |
-->

## Legacy ASCII equivalents

These ASCII keywords may be used directly in I❤️LA code as a redundant replacement for an equivalent Unicode expression. They may be removed in the future.

| ASCII keyword | Equivalent [special symbol](Special-Symbol)
|--- |---|  
|```int```  | `∫` |
|```matrix(m,n)``` | `ℝ^(m×n)` |
|```vector(n)``` | `ℝ^n` |
|```scalar``` | `ℝ` |
| ```sqrt``` | `√` |
| ```sum```  |  `∑` |
| ```^(-1)```  |  `⁻¹` |
| ```^T```  |  `ᵀ` |
