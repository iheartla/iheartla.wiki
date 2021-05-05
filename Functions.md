# Quickstart
The following example defines two functions ```f``` and ```g```, they both return a ```3×3``` matrix.
```
a = f(2) + g()

where 

f ∈ ℝ -> ℝ^(3×3)
g ∈ ∅ -> ℝ^(3×3)
```
# Grammar
## Function Type
The definition of function type is as follows.
```
params_separator = ','|';'|'x'|'×';

params_type = matrix_type | vector_type | scalar_type | set_type;

function_type = ((params_type {{hspace} params_separator {hspace} params_type})|'∅'|'{'{hspace}'}')
{hspace} ('→'|'->') {hspace} params_type;
```

The type of parameters and return value in a function can only be ```matrix```, ```vector```, ```scalar``` or ```set```. If a function requires no parameters, we use `{}` or `∅` to represent. 

We support four different separators among the parameters, they can be mixed. Every function must contain a single return value. 

We show several function types inside the ```where``` block as follows.
```
f: {} -> ℝ^(2 × 2): a function that takes no parameters and returns a matrix
g: ℝ^(2) -> ℝ^(2 × 2): a function that takes one vector as parameter and returns a matrix
h: scalar, scalar -> ℝ : a function that takes two scalar parameters and returns a scalar
```

## Template parameters
Parameters like matrix and vector may have symbols as their dimensions, if the symbols are not defined elsewhere, then such parameters are regarded as ```template parameters```, meaning the input can have any dimension. Otherwise we have to check the dimension be corresponding to other parameters in where block that use the same symbol.

In the following example, the parameter for function ```f``` must have the same dimension as vector ```B```, function call like ```f(B)``` is valid, but ```f(A)``` will cause an error.
```
A: ℝ^(m) : a vector with dimension m
B: ℝ^(k) : a vector with dimension k
f: ℝ^(k) -> ℝ^(k × k) : a function that takes two scalar parameters and returns a scalar
```

If ```k``` is only define inside the function, then the parameter can have any dimension. In this case, function call ```f(A)``` and ```f(B)``` are both valid, the return value will be a ```m×m``` matrix and ```n×n``` matrix respectively.

```
A: ℝ^(m) : a vector with dimension m
B: ℝ^(n) : a vector with dimension n
f: ℝ^(k) -> ℝ^(k × k) : a function that takes two scalar parameters and returns a scalar
```

## Function Usage
The way to call a function in our language is straightforward.
```
function_operator = func_id '(' {{hspace} expression {{hspace} params_separator {hspace} expression}} {hspace}')';
```
In our language, whether an identifier is a function or not is decided according to the parameter block. ```f(a)``` is function call with parameter ```a``` if ```f``` is defined as a function type in the parameter block, otherwise it's just a multiplication which is the same as ```f (a)```.

