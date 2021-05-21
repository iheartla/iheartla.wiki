An I❤️LA program is a pure text file. Each I❤️LA file compiles to a single function in a target programming language.
The following I❤️LA code compiles to a function that computes the product of three matrices followed by a quadratic form:

```
given 
A ∈ ℝ^(3×n)
B ∈ ℝ^(n×m)
C ∈ ℝ^(m×2)
x ∈ ℝ²

D = ABC
c = xᵀDᵀDx
```

An I❤️LA program consists of mathematical statements
declaring variable types (e.g., `A ∈`, etc.)
or defining variable values (e.g., `D =`, `c =`).
These statements can be interleaved.
The words `given` or `where` can optionally appear before type declarations.
Variables cannot be redefined; single-static assignment
sidesteps the potential ambiguity between mathematical equality and variable assignment.
There is no control flow.
The compiled function returns a struct containing all defined variables (e.g., `D` and `c`) for C++ and MATLAB, and an object with named members in Python. The last statement in an I❤️LA program is always returned,
even if it is anonymous (in the member named `ret`).
Undefined variables (e.g., `A`, `B`, `C`, `x`) become
parameters to the compiled function.
Type declarations are inferred in general and need only be specified for input
parameters.

## Additional Details

The following example demonstrates several additional features.

```
from trigonometry: sin, cos

c = sin²(a) cos²(b)

where
a ∈ ℝ: an angle in radians
b: ℝ: another angle in radians
```

Import statements (`from X: symbol`) must appear at the top of the file, above other kinds of lines.
In this example, the `sin()` and `cos()` functions are imported so they can be used.
More information about import statements can be found on the [Builtin Functions](Builtin-Functions) page.
I❤️LA only allows comments for type declarations via a trailing `:` followed by some text.
In type declarations, a colon `:` can also be used in place of `∈`.

# A note about single character identifiers

I❤️LA encourages the use of single character identifiers. This makes the math
more readable, particularly because juxtaposition implies multiplication in I❤️LA (e.g., the compiler reads `AB` as `A` times `B`). Multi-character identifiers are possible and do typically just work. For more information, see [Identifiers](Identifier).

# Type Declaration Grammar

All parameters must have type declarations. A type declaration's grammar:
```
where_condition::WhereCondition
    = id:identifier {hspace} (':'| IN) {hspace} type:la_type {{hspace} index:'index'} { {hspace} ':' {hspace} desc:description}
    ;
```
```identifier``` is the name of the parameter, `IN` is the unicode `∈` symbol, ```la_type``` specifies the [Data Type](Data-Types), ```description``` is an optional comment string.
All those ```{hspace}```s? Because juxtaposition and white space imply multiplication in I❤️LA, the language has to deal with carefully with spaces.
