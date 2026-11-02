An I❤️LA program is a plain text file. Each I❤️LA file compiles to a single class (Python) or struct (C++) whose constructor computes every definition, or to a MATLAB function returning a struct.
The following I❤️LA code computes the product of three matrices followed by a quadratic form:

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
declaring variable types (e.g., `A ∈`, etc.),
defining variable values (e.g., `D =`, `c =`),
or defining [local functions](Functions) (e.g., `f(x) = … where x ∈ ℝ`).
These statements can appear **in any order**: the compiler sorts definitions so that each comes after the symbols it uses (def-use analysis). This lets a document define its math in the order its prose explains it.
The words `given` or `where` can optionally appear before a block of type declarations, and there can be several such blocks.
Variables cannot be redefined; single-static assignment
sidesteps the potential ambiguity between mathematical equality and variable assignment.
There are no loops or mutation. Piecewise definitions (`{ … if …`), sums, set builders, and recursive local functions take their place.
The compiled class or struct has a field for every defined variable (e.g., `D` and `c`) and, in Python and C++, a method for every local function. The last statement in an I❤️LA program is always available,
even if it is anonymous (in the member named `ret`).
Undefined variables (e.g., `A`, `B`, `C`, `x`) become
parameters of the constructor.
Type declarations are inferred in general and need only be specified for input
parameters.

## Additional Details

The following example demonstrates several additional features.

```
sin, cos from trigonometry

c = sin²(a) cos²(b)
d, e = f(a)
f(t) = tuple(t, 2t) where t ∈ ℝ

where
a ∈ ℝ: an angle in radians
b: ℝ: another angle in radians
```

Import statements (`names from package`) are written one per line, conventionally at the top of the file.
In this example, the `sin()` and `cos()` functions are imported so they can be used.
More information about import statements can be found on the [Modules](Modules) and [Builtin Functions](Builtin-Functions) pages.
`d, e = …` *destructures* a value with several parts, such as a function returning a `tuple` (see [Functions](Functions)).
I❤️LA only allows comments for type declarations via a trailing `:` followed by some text.
In type declarations, a colon `:` can also be used in place of `∈`, and several symbols can share a declaration (`i, j ∈ ℤ`).
A `;` separates statements on the same line.

## Local scope

A local function or a summation can end with `where` followed by comma-separated declarations and definitions that only it can see.
Like top-level statements, these may be in any order. Parentheses end a summation's scope:

```
θ(i, f) = arccos((x_j-x_i)⋅(x_k-x_i)/(‖x_j-x_i‖ ‖x_k-x_i‖)) where i ∈ V, f ∈ F,
j, k = NeighborVerticesInFace(f, i)

L = (∑_(e ∈ E) ‖x_i - x_j‖² where i, j = Vertices(e))
```

# A note about single character identifiers

I❤️LA encourages the use of single character identifiers. This makes the math
more readable, particularly because juxtaposition implies multiplication in I❤️LA (e.g., the compiler reads `AB` as `A` times `B`). Multi-character identifiers are possible and do typically just work. For more information, see [Identifiers](Identifier).

# Type Declaration Grammar

All parameters must have type declarations. A type declaration's grammar:
```
la_where_condition::WhereCondition
    = id+:identifier {{hspace} ',' {hspace} id+:identifier} {hspace} (belong:':'| belong:IN | subset:SUBSET) {hspace} type:la_type {{hspace} attrib:attribute} { {hspace} ':' {hspace} desc:description}
    ;
```
```identifier``` is the name of the parameter, `IN` is the unicode `∈` symbol and `SUBSET` is `⊂`, ```la_type``` specifies the [Data Type](Data-Types), `attribute` is one of `index`, `vertices`, `edges`, `faces`, and ```description``` is an optional comment string.
All those ```{hspace}```s? Because juxtaposition and white space imply multiplication in I❤️LA, the language has to deal with carefully with spaces.
