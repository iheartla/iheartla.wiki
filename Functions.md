The following example defines two functions ```f``` and ```g```, both returning a ```3×3``` matrix. `f` takes one parameter and `g` takes none.
```
a = f(2) + g()

where 

f ∈ ℝ → ℝ^(3×3)
g ∈ ∅ → ℝ^(3×3)
```

For a function taking no parameters, `{}` or `∅` can be used.
For legacy ACSII support, `->` can be used in place of `→`.

## Special considerations

### Generic functions

Matrix and vector function parameters can have their dimensions symbolically defined, as in `f: ℝ^(k) -> ℝ^(k×k)`. In the following example, `k` is also the dimension of a vector `a`:
```
f: ℝ^(k) → ℝ^(k×k) : a function that takes a vector and returns a square matrix
a: ℝ^(k) : a vector with dimension k
b: ℝ^(m) : a vector with dimension m
```
That means `f(a)` is valid but `f(b)` is not.

If `k` is not also defined elsewhere, then the function is generic over vectors of any size, and the output will be a square matrix with the same dimension. In the following example, ```f(a)``` and ```f(b)``` are both valid. The return value of `f(a)` and `f(b)` will be an ```m×m``` and ```n×n``` matrix, respectively.

```
f: ℝ^(k) → ℝ^(k×k) : a function that takes a vector and returns a square matrix
a: ℝ^(m) : a vector with dimension m
b: ℝ^(n) : a vector with dimension n
```


## Grammar

### Declaring a function

The grammar for declaring a function:
```
params_separator = ','|';'|'x'|'×';

params_type = matrix_type | vector_type | scalar_type | set_type;

function_type::FunctionType
    = ((params+:params_type {{hspace} separators+:params_separator {hspace} params+:params_type})|empty:'∅'|'{'{hspace}'}') {hspace} ('→'|'->') {hspace} ret:params_type
    ;
```

The type of parameters and return value in a function can only be ```matrix```, ```vector```, ```scalar``` or ```set```. If a function requires no parameters, we use `{}` or `∅` to represent. 

We support four different separators among the parameters, they can be mixed. Every function must contain a single return value. 

Several function declarations:
```
f: {} → ℝ^(2 × 2): a function that takes no parameters and returns a matrix
g: ℝ^(2) → ℝ^(2 × 2): a function that takes one vector as parameter and returns a matrix
h: scalar, scalar → ℝ : a function that takes two scalar parameters and returns a scalar
```

### Calling a function

```
function_operator = func_id '(' {{hspace} expression {{hspace} params_separator {hspace} expression}} {hspace}')';
```
Whether an identifier is a function or not is determined by the type declarations. ```f(a)``` is a function call with parameter ```a``` if ```f``` is declared as a function, otherwise it's just multiplication as in ```f⋅a```. The type of `f` also affects how exponentiation
is interpreted: `f(a)²` is the same as `f(a)⋅f(a)` if `f` is a function, otherwise it is equivalent to `f⋅a²`.
