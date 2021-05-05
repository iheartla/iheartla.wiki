# Quickstart

The sum over all items in matrix ```A``` can be implemented as follows
```
a = sum_i sum_j A_ij

A ∈ ℝ^(3×3)
```
# Grammar
Summation is easy to use in our language.
```
sum_operator
    = SUM '_' identifier_alone {hspace}+ term
    | SUM '_(' {hspace} identifier_alone {hspace} 'for' {hspace} if_condition {hspace} ')' {hspace}+ term
    ;
```
We use ```identifier_alone``` to specify the subscript of summation. In addition, we can add if conditions to limit the subscript.

In the following example, parameter ```A``` is a sequence of scalar value, return value ```B``` is the summation over all the elements in ```A```.
```
B = sum_i A_i
where
A_k:scalar
```
The subscript ```k``` in the where block only means the parameter ```A``` is a sequence, it has nothing to do with the subscript in summation. We can use any identifier here. 

If we need to limit the range of the subscript, we can use the second definition as follows.
```
B = sum_(i for i < 10) A_i
where
A_k:scalar
```
Summation is defined as ```conservative```, it will not include ```addition``` and ```subtraction``` by default. In the following example the summation expression is ```A_i a```. If we do need to include addition here, we can wrap the expression with parenthesis, the new expression will be ```sum_i (A_i a + 3)```
```
B = sum_i A_i a + 3
where 
A_k:scalar
a:scalar
```
The output code for summation is in [Subscript](Example-Subscript) page.

## If conditions

If statement is used in summation or sparse matrix definition. We currently support only simple conditions such as ```>```,```≥```,```<```,```≤```,```=```,```≠```,```∈``` and ```∉```. 

In addition to the usual operators, a special operator ```±``` can also be used in expression that belongs to an if condition. It will generate a combined ```or``` statement in the output language
