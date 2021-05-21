Summation in I❤️LA takes its bounds from the
use of the index in the summand. For example, an I❤️LA implementation of linear blend skinning:
```
∑_i w_i T_i p
where
w_i ∈ ℝ
T_i ∈ ℝ^(4×4)
p ∈ ℝ⁴
```
The average row of a matrix can be written:
```
given
V ∈ ℝ^(n×3)

1/n ∑_i V_i,*
```

The sum over all elements of a matrix ```A``` can be implemented as follows:
```
a = ∑_i ∑_j A_ij

A ∈ ℝ^(3×3)
```

Summation is conservative, meaning it will not sum terms connected by addition and subtraction without parentheses. In the following example, the summation is over ```A_i a```. `3` will only be added once.
```
B = ∑_i A_i a + 3
where 
A_k ∈ ℝ^(2×2)
a ∈ ℝ
```
If we wish to add the 3 repeatedly, we can wrap the expression with parenthesis, as in ```∑_i (A_i a + 3)```.

## Special considerations

If we need to limit the range of the subscript, we can use a condition. For example:
```
B = sum_(i for i < 10) A_i
where
A_k ∈ ℝ^(2×2)
```

The subscript ```k``` used in the declaration of `A` declares ```A``` to be a sequence. A different subscript can be used to access elements of `A` elsewhere (not necessarily `k`).

More examples and output code for summation can be found on the [Subscript](Example-Subscript) page.

## Grammar
```
sum_operator
    = SUM '_' identifier_alone {hspace}+ term
    | SUM '_(' {hspace} identifier_alone {hspace} 'for' {hspace} if_condition {hspace} ')' {hspace}+ term
    ;
```
We use ```identifier_alone``` to specify the subscript of summation. The second form allows for conditions on the index.

Conditional statements are used in summation and sparse matrix definition. We currently support only simple conditions such as ```>```,```≥```,```<```,```≤```,```=```,```≠```,```∈``` and ```∉```.

In addition to the usual operators, a special operator ```±``` can also be used in conditional expressions. It will generate a combined ```or``` statement.
