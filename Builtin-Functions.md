The following example shows how to call the builtin functions: ```exp``` which can be called directly and ```sin``` which must be imported.
```
from trigonometry: sin

c = sin(a) + exp(b)

where

a ∈ ℝ
b ∈ ℝ
```

# Standard libraries 

## `from trigonometry`
A collection of functions acting on scalars.

| I❤️LA | Description |
|--- |----|
|`sin`| Sine
|`asin`| Arc/inverse sine
|`cos`| Cosine
|`acos`| Arc/inverse cosine
|`tan`| Tangent
|`atan`| Arc/inverse tangent
|`atan2`| 2-argument arctangent
|`sinh`| Hyperbollic sine
|`asinh`| Arc/inverse hyperbollic sine
|`cosinh`| Hyperbollic cosine
|`acosinh`| Arc/inverse hyperbollic cosine
|`tanh`| Hyperbollic tangent
|`atanh`| Arc/inverse hyperbollic tangent
|`cot`| Cotangent
|`sec`| Secant
|`csc`| Cosecant

## `from linearalgebra`
A collection of functions acting on matrices

| I❤️LA | Description |
|--- |----|
| `trace`<br> `tr` | Trace
| `diag` | build diagonal matrix from vector
| `vec` | Vectorize a matrix
| `det` | Determinant of matrix (alternatively just use builtin `\|M\|`)
| `rank` | Rank of matrix
| `inv` | Inverse of matrix (alternatively just use builtin `M⁻¹`)

# Grammar
There're many common functions in Linear algebra. In order to make them easy for users to call in different languages, we provide some of them as builtin functions. 

We categorize them into two types: functions that can be called ```directly``` or functions that require an ```import directive```.

## Functions that can be called directly

Some functions are too common that there's no need to put them into a separate package. Here is the list of them.
```
exp_func = 'exp' '(' {hspace} expression {hspace} ')'
log_func = 'log' '(' {hspace} expression {hspace} ')'
ln_func = 'ln' '(' {hspace} expression {hspace} ')'
sqrt_func = 'sqrt' '(' {hspace} expression {hspace} ')'
```
The parameter for all the four functions can only be ```scalar value```.

In order to use them, we need to import them at the beginning of the input file.
```
import = 'from' {hspace}+ package {hspace} ':' {hspace} names {{hspace} ',' {hspace} names};
```
If we want to use sin function from the trigonometry library, then we can write as follows
```
from trigonometry: sin
```

The grammar for those functions is very similar, here we only list two representatives.
```
sin_func = 'sin' {('^' integer) | unicode_integer} '(' {hspace} expression {hspace} ')';
atan2_func = 'atan2' '(' {hspace} expression {hspace} params_separator {hspace} expression {hspace} ')';
```
Atan2 function requires two parameters while other functions all require one parameter as sin function.

In addition to the normal function definition, we also provide a power parameter for those functions. Here ```sin^2(2)``` is the same as ```sin(2)^2```. 

We make the type of parameter be flexible. If the function is called without a power, then the parameter can be ```scalar```, ```vector``` and ```matrix```. Otherwise, the parameter must be ```scalar``` type. 



