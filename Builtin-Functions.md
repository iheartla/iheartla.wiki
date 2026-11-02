The following example shows how to call the builtin functions: ```exp``` which can be called directly and ```sin``` which must be imported.
```
sin from trigonometry

c = sin(a) + exp(b)

where

a ∈ ℝ
b ∈ ℝ
```

Imports can name several functions (`sin, cos from trigonometry`), all of them (`* from trigonometry`), or rename them (`sin as s from trigonometry`). See [Modules](Modules) for importing from other I❤️LA files and [Mesh Modules](Mesh-Modules) for the mesh functions.

# Called directly (no import)

| I❤️LA | Description |
|--- |----|
| `exp(x)` | Exponential (matrix exponential for a matrix)
| `log(x)`, `ln(x)` | Natural logarithm (matrix log for a matrix)
| `log₂(x)`, `log_2(x)` | Base-2 logarithm
| `log₁₀(x)`, `log_10(x)` | Base-10 logarithm
| `sqrt(x)`, `√x` | Square root
| `min(a, b, …)`, `max(a, b, …)` | Smallest or largest argument, or element of a set: `min(S)`
| `tuple(a, b, …)` | Several values at once, for a function's result (destructure with `a, b = …`)
| `sequence(U, s)` | A copy of the sequence of sets `U` with `s` appended
| `vertexset(S)`, `edgeset(S)`, `faceset(S)`, `cellset(S)`, `CellularSet(…)` | Mesh element sets; see [Mesh Modules](Mesh-Modules)

# Standard libraries 

## `from trigonometry`
A collection of functions acting on scalars.

| I❤️LA | Description |
|--- |----|
|`sin`| Sine
|`asin`, `arcsin`| Arc/inverse sine
|`cos`| Cosine
|`acos`, `arccos`| Arc/inverse cosine
|`tan`| Tangent
|`atan`, `arctan`| Arc/inverse tangent
|`atan2`| 2-argument arctangent
|`sinh`| Hyperbolic sine
|`asinh`, `arsinh`| Inverse hyperbolic sine
|`cosh`| Hyperbolic cosine
|`acosh`, `arcosh`| Inverse hyperbolic cosine
|`tanh`| Hyperbolic tangent
|`atanh`, `artanh`| Inverse hyperbolic tangent
|`cot`| Cotangent
|`sec`| Secant
|`csc`| Cosecant

## `from linearalgebra`
A collection of functions acting on matrices

| I❤️LA | Description |
|--- |----|
| `trace`<br> `tr` | Trace
| `diag` | build diagonal matrix from vector
| `vec` | Vectorize a matrix (or any variable, as [derivatives](Derivatives) do)
| `vec⁻¹`, `inversevec` | Inverse of `vec`: `vec⁻¹_x(v)` or `inversevec(x, v)` reshapes `v` to the shape of `x`
| `det` | Determinant of matrix (alternatively just use builtin `\|M\|`)
| `rank` | Rank of matrix
| `null` | Basis of the null space
| `orth` | Orthonormal basis of the range
| `inv` | Inverse of matrix (alternatively just use builtin `M⁻¹`)
| `svd` | Singular value decomposition: `U, Σ, V = svd(A)`

# Grammar
There're many common functions in Linear algebra. In order to make them easy for users to call in different languages, we provide some of them as builtin functions. 

We categorize them into two types: functions that can be called ```directly``` or functions that require an ```import directive```.

## Functions that can be called directly

Some functions are too common that there's no need to put them into a separate package. Here is the list of them.
```
exp_func = 'exp' '(' {hspace} expression {hspace} ')'
log_func = ('log₂' | 'log₁₀' | 'log' ['_2' | '_10']) '(' {hspace} expression {hspace} ')'
ln_func = 'ln' '(' {hspace} expression {hspace} ')'
sqrt_func = 'sqrt' '(' {hspace} expression {hspace} ')'
minmax_func = ('min' | 'max') '(' {hspace} expression {{hspace} params_separator {hspace} expression} {hspace} ')'
```

## Functions that require an import

```
import = (import_var {{hspace} ',' {hspace} import_var} | '*') {hspace} 'from' {hspace}+ package {'(' params ')'};
import_var = name {{hspace}+ 'as' {hspace}+ rename};
```
If we want to use sin function from the trigonometry library, then we can write as follows
```
sin from trigonometry
```

The grammar for those functions is very similar, here we only list two representatives.
```
sin_func = 'sin' {('^' integer) | unicode_integer} '(' {hspace} expression {hspace} ')';
atan2_func = 'atan2' '(' {hspace} expression {hspace} params_separator {hspace} expression {hspace} ')';
```
Atan2 function requires two parameters while other functions all require one parameter as sin function.

In addition to the normal function definition, we also provide a power parameter for those functions. Here ```sin^2(2)``` is the same as ```sin(2)^2```. 

We make the type of parameter be flexible. If the function is called without a power, then the parameter can be ```scalar```, ```vector``` and ```matrix```. Otherwise, the parameter must be ```scalar``` type. 
