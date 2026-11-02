At the heart of linear algebra are operators that act on scalars, vectors, and matrices. I❤️LA supports most common operators.

Unless otherwise noted, in the subsequent examples let
  - `a∈ℝ^n`, `b∈ℝ^n` are vectors
  - `A∈ℝ^(m×n)`, `B∈ℝ^(n×k)` are matrices
  - `s∈ℝ` is a scalar

| Example I❤️LA code| Description |
|------------------|-------------|
| `a+b`<br>`a-b` | Vector addition, subtraction
| `A+B`<br>`A-B` | Matrix addition, subtraction
| `AB`, `A⋅B` | Matrix multiplication 
| `sA`, `s⋅A` | Scalar-Matrix multiplication
| `a/s`,`a÷s` | Vector-scalar division
| `A/s`,`A÷s` | Matrix-scalar division
| `sb`, `s⋅b` | Scalar-Vector multiplication
| `Ab`, `A⋅b` | Matrix-Vector multiplication
| `a⋅b` | Dot product between vectors
| `⟨a,b⟩`, `<a,b>` | Inner product between vectors
| `A:C` | Frobenius inner product between vectors, `C∈ℝ^(m×n)`
| `A⊙C`,`A∘C` | Hadamard (element-wise) product, `C∈ℝ^(m×n)`
| `A⊗C` | Kronecker product, `C∈ℝ^(k×l)`
| `a×b` | Cross product, `a∈ℝ³`, `b∈ℝ³`
| `‖a‖` | Vector 2-norm
| `‖a‖₁` | Vector 1-norm
| `‖a‖_∞` | Vector infinity-norm
| `‖A‖` | Matrix Frobenius norm
| `‖A‖_F` | Matrix Frobenius norm
| `\|A\|` | Matrix determinant
| `Aᵀ` | Matrix transpose
| `A⁻¹` | Square matrix inverse, `A ∈ ℝ^(n×n)`
| `A⁺` | Moore–Penrose pseudo-inverse
| `A⁻¹b` | Solve square matrix against vector, `A ∈ ℝ^(n×n)` 
| `A²` | Matrix squared (equivalent to `A A`)
| `A^s` | Matrix to scalar power
| `exp(A)` | Matrix exponential
| `log(A)` | Matrix log
| `A\b` | Solve square matrix against vector, `A ∈ ℝ^(n×n)` 
| `A⁻¹B` | Solve square matrix against matrix, `A ∈ ℝ^(n×n)`
| `A\B` | Solve square matrix against matrix, `A ∈ ℝ^(n×n)`
| `BᵀA⁻¹` | Solve square matrix against transpose of matrix, `A ∈ ℝ^(n×n)`
| `A+(c⊗𝟙_1,n)`  | Add vector to each column of matrix, `c∈ℝ^m`
| `A+(𝟙_m,1⊗cᵀ)` | Add vector to each row of matrix, `c∈ℝ^n`
| `A⊙(c⊗𝟙_1,n)`  | Element-wise multiply vector to each column of matrix, `c∈ℝ^m`
| `A⊙(𝟙_m,1⊗cᵀ)` | Element-wise multiply vector to each row of matrix, `c∈ℝ^n`
| `min(a, b, c)`, `max(a, b)` | Minimum, maximum of scalars (or of a [set](Sets): `min(S)`)
| `∂f/∂x`, `∂²f/∂x²` | Gradient and Hessian (see [Derivatives](Derivatives))
| `S ∪ T`, `S ∩ T`, `S - T`, `\|S\|` | Set union, intersection, difference, size (see [Sets](Sets))

Most pure-scalar math works as expected.

## Special operators

One-dimensional integrals can be written in I❤️LA as

```
∫_0^1 tA+t²B 𝕕t
```

(The variable of integration is written with `𝕕`. Before the I❤️MESH extensions it was `∂`, which now means a [partial derivative](Derivatives).)

Optimization procedures may be written as

```
given
  y∈ℝ^n

f = min_(x ∈ ℝ^n) ‖x - y‖²
```
where `f` will be scalar (`f∈ ℝ`).

Or as

```
given
  y∈ℝ^n

z = argmin_(x ∈ ℝ^n) ‖x - y‖²
```
where `z` will be the same type as `x` (`z∈ ℝ^n`).

And analogously with `max` and `argmax`.

Several variables can be optimized together; destructure the result:

```
u, v = argmin_(u ∈ ℝ^3, v ∈ ℝ) ‖u - y‖² + v²
```

# Grammar
In addition to the normal operators like addition, subtraction, multiplication, division, summation, we list other operators outside a block matrix. The corresponding operators inside a block matrix are a little different due to the usage of ```hspace```, please check the source code for more details.

### Power
We use two special rules to differentiate transpose and inverse matrix from the normal power.
```
power_operator = factor {hspace} '^T'
               | factor {hspace} ('^(-1)' | '⁻¹')
               | factor {hspace} ('^' factor | unicode_integer)
               ;
```
For the first rule, if ```T``` hasn't been defined, then it means transpose operator, otherwise it's regarded as the normal power.

For the second rule, ```factor``` is supposed to be a matrix.

For the general rule, the power ```factor``` must be scalar type.

### Norm
Our grammar for norm support additional subscript and superscript.
```
norm_operator = ('||' {hspace} expression {hspace} '||'
    | '‖' {hspace} expression {hspace} '‖'
    | '|' {hspace} expression {hspace} '|')
    [
    ( '_' (integer|'F'|'*'|'∞'|identifier_alone) '^' factor)
    | ( '_' (integer|'F'|'*'|'∞'|identifier) )
    | ( '_(' (integer|'F'|'*'|'∞'|identifier) ')' ['^' factor])
    | ( '^' factor ['_' (integer|identifier|'*'|'∞')] )
    ]
    ;
```

If ```expression``` is a scalar, then norm will be the absolute value.

If ```expression``` is a vector, the subscript and superscript can appear together. If ```v``` is ```n``` vector and ```M``` is a ```n×n``` matrix, then the expression ```||v||_M``` is translated as ```sort(vᵀ * M * v)```.

If ```expression``` is a matrix, the subscript can only be ```F``` or ```∞```, representing the ```frobenius norm``` and the ```nuclear norm```.

### Products
We support various products like ```inner product```, ```frobenius product```, ```hadamard product```, ```cross product```, ```kronecker product``` and ```dot product```. 
```
inner_product_operator = (('<' {hspace} expression {hspace} ',' {hspace} expression {hspace} '>')
    | ('⟨' {hspace} expression {hspace} ',' {hspace} expression {hspace} '⟩'))
    {'_' identifier}
    ;
frobenius_product_operator = factor {hspace} ':' {hspace} factor;
hadamard_product_operator = factor {hspace} '∘' {hspace} factor;
cross_product_operator = factor {hspace} '×' {hspace} factor;
kronecker_product_operator = factor {hspace} '⊗' {hspace} factor;
dot_product_operator = factor {hspace} '⋅' {hspace} factor;
```
Most of these products have similar grammar while inner product supports additional subscript. For expression like ```c = <a, b>_M```, if ```a``` and ```b``` are ```n``` vectors and ```M``` is ```n×n``` matrix then ```c``` is a scalar ```c = bᵀ * M * a```

For ```inner product```, ```cross product``` and ```dot product```, the two ```factors``` must be vectors with same dimension. For ```cross product```, the dimension must be ```3```.

For ```frobenius product```, ```hadamard product``` and ```kronecker product```, they can be either vectors or matrices with same dimensions.

### Transpose Operator
```
trans_operator = factor 'ᵀ';
```
We support two methods to define transpose operator. Either normal ```^T``` in ```power``` operator or a unicode ```ᵀ```


### Solver Operator
This operator allows users to solve an linear equation.
```
solver_operator = factor {hspace} '\' {hspace} factor
                | factor {hspace} ('^(-1)' | '⁻¹') {hspace} factor
                ;
```
The following example will calculate ```x``` that satisfies ```Ax = B```.
```
x = B \ A 
where
A: ℝ ^ (2 × 2): a matrix
B: ℝ ^ (2 × 2): a matrix 
```

### Integral Operator
Integral operator can only output code for Numpy and Latex. We support two ways to specify the upper bound and lower bound for integration.
```
integral_operator = (INT|'∫') '_' (domain | (sub_factor {hspace} '^' {hspace} sub_factor )) {hspace} expression {hspace} '𝕕' identifier_alone;

domain = '[' {hspace} (integer|identifier_alone) {hspace} ',' {hspace} (integer|identifier_alone) ']';
```
In the following example, ```b``` and ```c``` are the same. The variable is ```i``` and the integrand is ```i*a```. The limits of the integral are ```1``` and ```2```.
```
b = int_[1, 2] ia 𝕕i
c = int_1^2 ia 𝕕i
where 
a: scalar
```

### Optimization Operator
Optimization generates NumPy (SciPy), C++ ([LBFGSpp](https://github.com/yixuan/LBFGSpp); bounds and equalities become box constraints, other constraints are errors), MATLAB (`optimvar`), and LaTeX. 
```
optimize_operator = ('min'|'max'|'argmin'|'argmax') '_(' {hspace} where_condition_terse {{hspace} ',' {hspace} where_condition_terse} {hspace} ')'
{hspace} expression {{hspace} {separator} {hspace} SUBJECT_TO {hspace} {separator} {hspace} multi_cond};
```
In this example, ```i``` is the variable with real type, the object function is ```3i+a```, the optimization contains two constraints, ```i>4``` and ```i<9```, ```b``` is set as the minimized value.
```
b = min_(i ∈ ℝ) 3i+a
s.t.
i > 4
i < 9 

where 

a: scalar 
```
