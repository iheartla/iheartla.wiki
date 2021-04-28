Identifiers are used in two ways, with or without subscripts. 
# Identifier without subscripts
Identifiers can be composed of a single character or multiple characters or characters wrapped by backticks.

A single character can be any ascii symbol and symbol from three unicode types: Letter ```lowercase```, ```uppercase``` and ```other```. A single character can also has multiple unicode modifier symbol.

If we use backticks, then the content can be any symbols except backtick symbol. Below is the grammar for identifier.

```
identifier_alone = !KEYWORDS /[A-Za-z\p{Ll}\p{Lu}\p{Lo}]\p{M}*/ | '`' /[^`]*/ '`'
```




# Identifier with subscripts
Identifier with subscripts usually represents an item in a sequence or matrix. For now, the maximum count of subscripts is 2.
```
identifier_with_subscript = identifier_alone '_' identifier_alone {identifier_alone};
```
For identifier with one subscript, if it's used inside the where block, then the parameter will be a sequence of specific type. If it's used inside summation, then the subscript is the summation base.

For identifier with two subscripts, it means the an item in a matrix. In the following example, matrix C is computed by the elementwise product of matrix A and B.
```
C_ij = A_ij B_ij
where
A: ℝ ^ (2 × 2): a matrix
B: ℝ ^ (2 × 2): a matrix
```
