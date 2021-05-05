Identifier with subscripts usually represents an item in a vector, matrix or sequence. For now, the maximum count of subscripts is `3` (E.g. ```A_1,2,3``` is valid if ```A``` is defined as a sequence of matrix).
```
identifier_with_subscript = identifier_alone '_' identifier_alone {identifier_alone};
```
For identifier with one subscript, if it's used inside the where block, then the parameter will be a sequence of the specified type. If it's used inside summation, then the subscript can be the summation base.

For identifier with two subscripts, it means the an item in a matrix or an item of a vector in a sequence. In the following example, matrix C is computed by the elementwise product of matrix A and B.
```
C_ij = A_ij B_ij
where
A: ℝ ^ (2 × 2): a matrix
B: ℝ ^ (2 × 2): a matrix
```
