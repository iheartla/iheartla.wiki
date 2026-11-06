I❤️LA has two kinds of functions: **local functions**, defined in I❤️LA, and **function parameters**, which the calling code passes in (callbacks).

## Local functions

```
f(x) = x² + 1 where x ∈ ℝ
y = f(3)
```

A local function is defined with its parameters on the left and their types in a `where` clause on the same statement.
It has at least one argument: a parameter in `( )` or `[ ]`, or a subscript (`f_x`, `fᵢ`; see [Subscript parameters](#subscript-parameters)). Without one, `y = b + c where b ∈ ℝ, c ∈ ℝ` is an ordinary definition of `y` with the parameters `b` and `c`, and `f() = …` is an error.
After the parameter types, more comma-separated definitions may follow. They are local to the function and may be in any order:

```
area(f) = ½ ‖(x_j-x_i)×(x_k-x_i)‖ where f ∈ F,
i, j, k = OrientedVertices(f)
```

The body can be any expression, including a piecewise one. Here the `where` follows the last branch:

```
f(x) = { 1-|x| if |x| < 1
         0 otherwise where x ∈ ℝ
```

* A local function may use the program's parameters and definitions (`f(x) = x + z where x ∈ ℝ` with `z` defined elsewhere).
* Local functions may call each other and themselves (recursion):
  ```
  F(n) = { 1 if n ≤ 1
           n F(n-1) otherwise where n ∈ ℤ
  ```
* A parameter can be a sequence (`x_i ∈ ℝ`, used as `x_1` inside), a set (`S ∈ {ℤ}`), a subset of a set (`U ⊂ V`), or an element of a set (`x ∈ S`, checked at run time).
* Integer arguments are converted for real parameters; expressions can be arguments (`f(2y)`, `f(A y)`).
* In the generated code, a local function is a method of the class or struct.

### Subscript parameters

Mathematical notation often puts parameters in subscripts. A local function may do so:

```
θ_i,f = arccos(…) where i ∈ V, f ∈ F, …
aₘ(x) = m x where m, x ∈ ℝ
```

The subscripts come first in the parameter list: `θ_1,2`, `θ(1, 2)`, `a_2(3)`, `aₘ(3)` with `m` defined, and `a(2, 3)` are all calls.

### Multiple return values

`tuple(…)` returns several values, which a destructuring definition unpacks:

```
f(x) = tuple(x, 2x) where x ∈ ℝ
a, b = f(3)
```

### Overloading

A name can have several definitions (or declarations) with different parameter types. Calls pick the definition whose parameter types match, using I❤️LA's types (so `vertex` and `face` parameters differ even though both are integers in the generated code):

```
aₘ(f) = f + m where f, m ∈ ℤ
aₘ(f) = f + m where f, m ∈ ℝ
Vertices(e) = … where e ∈ E
Vertices(f) = … where f ∈ F
```

## Function parameters

The following example declares two function parameters ```f``` and ```g```, both returning a ```3×3``` matrix. `f` takes one parameter and `g` takes none.
```
a = f(2) + g()

where 

f ∈ ℝ → ℝ^(3×3)
g ∈ ∅ → ℝ^(3×3)
```

For a function taking no parameters, `{}` or `∅` can be used.
For legacy ACSII support, `->` can be used in place of `→`.
Parameters are separated by `,`, `;`, `×`, or `x`, and a function may return several values (`h ∈ ℝ^3 → ℝ, ℝ^3`).
Parameter and return types can be scalars, vectors, matrices, sets, or tuples (`N ∈ ℤ → {ℤ}`).

A function parameter declared with a subscript takes the subscript as its first argument: `D_i ∈ ℝ^3 → ℝ` declares `D ∈ ℤ × ℝ^3 → ℝ`, and `D_i(u_i)` calls `D(i, u_i)`. (Sequences of functions are no longer supported.)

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

### Declaring a function parameter

```
params_separator = /[,;x×]/;

params_type = matrix_type | vector_type | scalar_type | set_type | tuple_type;

function_type::FunctionType
    = ((params+:params_type {{hspace} separators+:params_separator {hspace} params+:params_type})|empty:'∅'|'{'{hspace}'}') {hspace} ('→'|'->') {hspace} ret+:params_type {{hspace} ret_separators+:params_separator {hspace} ret+:params_type}
    ;
```

Several function declarations:
```
f: {} → ℝ^(2 × 2): a function that takes no parameters and returns a matrix
g: ℝ^(2) → ℝ^(2 × 2): a function that takes one vector as parameter and returns a matrix
h: scalar, scalar → ℝ : a function that takes two scalar parameters and returns a scalar
```

### Defining a local function

```
local_func::LocalFunc
    = name:identifier_alone '_' subs+:identifier_alone {{','} subs+:identifier_alone} {'(' params+:identifier_alone {params_separator params+:identifier_alone} ')'}
    | name:identifier_alone '(' params+:identifier_alone {params_separator params+:identifier_alone} ')'
      '=' expr:right_hand_side [line] (WHERE | GIVEN) defs+:where_condition {',' defs+:where_condition} {',' [line] extra+:general_assign}
    ;
```
(simplified: `[ ]` may replace `( )`, and the name may carry Unicode subscripts instead, as in `aₘ(x)`. Either subscripts or at least one parameter are required.)

### Calling a function

```
function_operator = func_id ['_' subs] '(' {{hspace} expression {{hspace} params_separator {hspace} expression}} {hspace}')';
```
Whether an identifier is a function or not is determined by its declaration or definition. ```f(a)``` is a function call with parameter ```a``` if ```f``` is a function, otherwise it's just multiplication as in ```f⋅a```. The type of `f` also affects how exponentiation
is interpreted: `f(a)²` is the same as `f(a)⋅f(a)` if `f` is a function, otherwise it is equivalent to `f⋅a²`.
