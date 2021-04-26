I❤️LA uses 1-based indexing. If a parameter is used as an index, we provide a way to let users decide whether it will keep the original indexing from the output language. In the parameter block, we can append a keyword ```index``` to the data type.

In the following example, ```a```, ```b```, ```c``` will keep the original indexing. If the output language is C++, then they will be used as 0 based indexing. If the output language is Matlab (Support in future), then it's the same as without ```index``` keyword.
```
a: ℤ index : an index value
b: ℤ^4 index : an index vector
c: ℤ^(4×4) index: an integer matrix
```
