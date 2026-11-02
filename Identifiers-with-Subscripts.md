Identifiers with subscripts refer to elements of a [vector](Vectors-and-Matrices), [matrix](Vectors-and-Matrices), or [sequence](Data-Types).
To access the first element in a vector or sequence, write `s_1`. To access the `i`-th element, write `s_i`.
To access the top-left element of a matrix, write `A_1,1`. To access the `i,j` element, write `A_i,j`.
The comma is optional when it's unambiguous to omit (e.g., matrices accessed by single-letter identifiers), so you can write `A_ij` instead of `A_i,j`. You cannot write `A_11`, since that is confusing.

Subscripts can also be:
* Unicode subscript digits and letters: `x₂`, `A₁,₂`, `xᵢ`, `aₙ` (letters `ₐ ₑ ₒ ₓ ₕ ₖ ₗ ₘ ₙ ₚ ₛ ₜ ᵢ ⱼ`).
* Expressions in parentheses: `x_(i+1)`, `x_(bx_j)` (indexing `x` by the `j`-th element of the index sequence `bx`).
* Parameters of a [local function](Functions): `θ_i,f` calls the function `θ` with `i` and `f`.
* On a [set](Sets), `S_1` is its smallest element.

You can also use identifiers with subscripts to define vectors, matrices, and sequences.
In the following example, `u_i` is a sequence of 4-dimensional vectors. `v_i` is constructed as a sequence of 4-dimensional vectors, where each element is the corresponding element of `u_i` transformed by a matrix `M`:

```
v_i = Mu_i
where
M ∈ ℝ^(4×4)
u_i ∈ ℝ^4
```

In a type declaration, an identifier with one subscript declares a sequence of the specified type. In this example, `u` is a sequence of 4D vectors. (For a function type, `D_i ∈ ℝ^3 → ℝ`, the subscript is instead the function's first argument.)

Subscripts are also used in [summation](Summations) and when defining [sparse matrices](Vectors-and-Matrices).

# Edge cases

To access an entire row or column of a matrix, use an asterisk as in `A_i,*` or `A_*,i`. The type of a matrix row or column is a [vector](Vectors-and-Matrices).

If you declare two sequences with the same subscript letter (e.g., `a_i ∈ ℝ` and `b_i ∈ ℝ`), then `a` and `b` are assumed to have the same length. This is checked at runtime.

The maximum number of subscripts is `3`. For example, ```A_1,2,3``` is valid if ```A``` is defined as a [sequence](Data-Types) of matrices.

# Grammar

```
identifier_with_subscript::IdentifierSubscript
    = (left:identifier_alone '_' right+:(integer | '*' | identifier_alone) {
    (',' right+:'*')
    | ({','} right+:(integer | identifier_alone)) } )
    |
    (left:identifier_alone '_(' right+:(integer | '*' | identifier_alone) {
    (',' right+:'*')
    | ({','} right+:(integer | identifier_alone)) } ')' )
    |
    ( left:identifier_alone right+:(sub_integer|unicode_subscript) {
    (',' right+:'*')
    | ({','} right+:(sub_integer|unicode_subscript)) } )
    |
    (left:identifier_alone '_(' exp+:('*' | expression) {
    (',' exp+:'*')
    | (',' exp+:expression) } ')' )
    ;
```
