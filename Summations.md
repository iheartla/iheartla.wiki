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

## Ranges

Besides taking its bounds from the summand, a summation can range over:

| Form | Range |
|---|---|
| `∑_(i ∈ S) x_i` | the elements of a set `S`, or of a set-valued call such as `∑_(f ∈ Faces(v))` |
| `∑_(i, j ∈ E) A_ij` | the pairs in a set of pairs `E` |
| `∑_(i=1)^n x_i` | an explicit integer range (`∑_(i=a)^(b-1)` for an expression bound) |
| `∑_(i for i < 10) A_i` | the summand's range, filtered by a condition |

The same forms work for unions of sets: `∪_i U_i`, `∪_(i ∈ T) N(i)`, `∪_(i=a)^b U_i` (see [Sets](Sets)).

## Local definitions

A summation can end with `where` and comma-separated definitions that are evaluated for each term. Parentheses end the scope:

```
L = 1/|E| ∑_(e ∈ E) ‖x_i - x_j‖² where i, j = Vertices(e)
y = (∑_(j ∈ S) a b where a, b = v_j) + 1
```

## Conditions

If we need to limit the range of the subscript, we can use a condition. For example:
```
B = sum_(i for i < 10) A_i
where
A_k ∈ ℝ^(2×2)
```

The subscript ```k``` used in the declaration of `A` declares ```A``` to be a sequence. A different subscript can be used to access elements of `A` elsewhere (not necessarily `k`).


## Grammar
```
sum_operator::Summation
    = ((SUM | '∪') '_' sub:identifier_alone {hspace}+ ['-'] term
    | (SUM | '∪') '_(' id:identifier_alone 'for' cond:if_condition ')' ['-'] term
    | (SUM | '∪') '_(' id:identifier_alone '=' lower:expression ')^' upper:(identifier_alone|integer) ['-'] term
    | (SUM | '∪') '_(' id:identifier_alone '=' lower:expression ')^(' upper:expression ')' ['-'] term
    | (SUM | '∪') '_(' enum+:identifier_alone {',' enum+:identifier_alone} IN range:(function_operator | builtin_operators | identifier_alone) ')' ['-'] term
    ) {[line] (WHERE | WITH) extra+:general_assign {',' [line] extra+:general_assign}}
    ;
```
(simplified: whitespace omitted). We use ```identifier_alone``` to specify the subscript of summation.

Conditions are used in summation, set builders, piecewise definitions, and optimization constraints. They compare with ```>```,```≥```,```<```,```≤```,```=```,```≠```,```∈``` and ```∉``` (also ```==```, ```!=```, ```>=```, ```<=```), and combine with `and`, `or`, and parentheses.

In addition to the usual operators, a special operator ```±``` can also be used in conditional expressions. It will generate a combined ```or``` statement.
