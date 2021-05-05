# Quickstart
The following identifiers are all valid: the second one consists of multiple characters, the third one uses backtick to wrap special characters ```_``` and ```^```.
```
a = 1
abc = 2
`s_d^` = 3
```
# Grammar
Identifiers are used in two ways, with or without subscripts. 
## Identifier without subscripts
Identifiers can be composed of a single character or multiple characters or characters wrapped by backticks, but they can't start with a digit.

A single character can be any ascii symbol and symbol from three unicode types: Letter ```lowercase```, ```uppercase``` and ```other```. A single character can also has multiple unicode ```modifier``` symbol.

If we use backticks, then the content can be any symbols except backtick symbol. Below is the grammar for identifier.

```
identifier_alone = !KEYWORDS (/[A-Za-z\p{Ll}\p{Lu}\p{Lo}]\p{M}*([A-Z0-9a-z\p{Ll}\p{Lu}\p{Lo}]\p{M}*)*/ | '`' /[^`]*/ '`')
```

Since I❤️LA supports juxtaposition as multiplication, a multi-character identifier may be also regarded as a multiplication. In order to handle the ambiguity, I❤️LA will parse identifiers with more characters ```greedily``` from left to right. 

In the following example, ```uvwxyz``` will be parsed as a multiplication of ```uvw```, ```xy``` and ``` z```
```
a = uvwxyz

where

uvw ∈ ℝ 
u ∈ ℝ 
uv ∈ ℝ 
vw ∈ ℝ  
w ∈ ℝ  
xy ∈ ℝ  
z ∈ ℝ   
```


## Identifier with subscripts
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
