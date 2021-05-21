Identifiers with subscripts refer to elements of a [vector](vector), [matrix](matrix), or [sequence](sequence).
To access the first element in a vector or sequence, write `s_1`. To access the `i`-th element, write `s_i`.
To access the top-left element of a matrix, write `A_1,1`. To access the `i,j` element, write `A_i,j`.
The comma is optional when it's unambiguous to omit (e.g., matrices accessed by single-letter identifiers), so you can write `A_ij` instead of `A_i,j`. You cannot write `A_11`, since that is confusing.

You can also use identifiers with subscripts to define vectors, matrices, and sequences.
In the following example, `u_i` is a sequence of 4-dimensional vectors. `v_i` is constructed as a sequence of 4-dimensional vectors, where each element is the corresponding element of `u_i` transformed by a matrix `M`:

```
v_i = Mu_i
where
M ∈ ℝ^(4×4)
u_i ∈ ℝ^4
```

In a type declaration, an identifier with one subscript declares a sequence of the specified type. In this example, `u` is a sequence of 4D vectors.

Subscripts are also used in [summation](summation) and when defining [sparse matrices](matrix).

# Edge cases

To access an entire row or column of a matrix, use an asterisk as in `A_i,*` or `A_*,i`. The type of a matrix row or column is a [vector](vector).

If you declare two sequences with the same subscript letter (e.g., `a_i ∈ ℝ` and `b_i ∈ ℝ`), then `a` and `b` are assumed to have the same length. This is checked at runtime.

The maximum number of subscripts is `3`. For example, ```A_1,2,3``` is valid if ```A``` is defined as a [sequence](sequence) of matrices.

# Grammar

```
identifier_with_subscript::IdentifierSubscript
    = (left:identifier_alone '_' right+:(integer | '*' | identifier_alone) {
    (',' right+:'*')
    | ({','} right+:(integer | identifier_alone)) } )
    |
    ( left:identifier_alone right+:sub_integer {
    (',' right+:'*')
    | ({','} right+:(sub_integer)) } )
    ;
```
