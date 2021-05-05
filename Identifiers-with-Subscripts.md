# Quick start

Identifiers with subscripts refer to elements of a [vector](vector), [matrix](matrix), or [sequence](sequence).
To access the first element in a vector or sequence, write `s_1`. TO access the `i`-th element, write `s_i`.
To access the top-left element of a matrix, you can write `A_1,1`. To access the `i,j` element, you can write `A_i,j`.
The comma is optional when it's unambiguous to omit it (matrices with single-digit subscript identifiers), so you can write `A_11` instead of `A_1,1` and `A_ij` instead of `A_i,j`.

You can also use identifiers with subscripts to define vectors, matrices, and sequences.
In the following example, `u_i` is a sequence of 4-dimensional vectors. `v_i` is constructed as a sequence of 4-dimensional vectors, where each element is the corresponding element of `u_i` transformed by a matrix `M`:

```
v_i = Mu_i
where
M ∈ ℝ^(4×4)
u_i ∈ ℝ^4
```

An identifier with one subscript in the `where` statements defines a sequence of the specified type.

Subscripts are also used in [summation](summation) and when defining [sparse matrices](matrix).

[Move this example to sparse matrices page.] For example, to define a (sparse) diagonal matrix from a vector:

```
A_ii = v_i
where
A ∈ ℝ^(n×n)
v ∈ ℝ^n
```

[I'm not sure what this is referring to:] If it's used inside summation, then the subscript can be the summation base.

# Edge cases

To access an entire row or column of a matrix, use an asterisk as in `A_i,*` or `A_*,i`. The type of a matrix row or column is a [vector](vector).

The maximum number of subscripts is `3`. For example, ```A_1,2,3``` is valid if ```A``` is defined as a [sequence](sequence) of matrices.

# Grammar

```
identifier_with_subscript = identifier_alone '_' identifier_alone {identifier_alone};
```
