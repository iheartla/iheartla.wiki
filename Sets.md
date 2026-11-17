Sets in I❤️LA are unordered collections of scalars, tuples, or vectors. They are typically sets of integers that index into sequences or [mesh elements](Mesh-Modules).

## Set types

```
S ∈ {ℤ}            : a set of integers
E ∈ {ℤ × ℤ}        : a set of pairs of integers (also {ℤ²} or {ℤ^2})
P ∈ {ℤ × ℝ}        : a set of (integer, real) pairs
X ∈ {ℝ^(3)}        : a set of 3-vectors ({ℝ³} and {ℝ^3} are sets of triples)
Y ∈ {ℝ^(3) × ℤ}    : a set of (vector, integer) pairs
T ∈ {ℤ} index      : a set of indices (0-based in C++ and NumPy, 1-based in MATLAB)
R ⊂ S              : R is a subset of S, with S's element type
U_i ⊂ V            : a sequence of subsets of V
N ∈ ℤ → {ℤ}        : a function returning a set
```

`⊂` can also type a [local function](Functions)'s parameter: `f(U) = … where U ⊂ V`. A parameter declared `x ∈ S` (with `S` a set) is an element of `S`; membership is checked at run time.

## Building sets

```
A = {1, 2, 3}                          : a literal
B = {x_i for i ∈ S if x_i > 0}         : set builder (also ∀ instead of for)
C = {i | i ∈ S, i > 2}                 : set builder, mathematician's notation
D = {j for j ∈ VertexOneRing(i) if ‖x_i - x_j‖² < d}
```

The range after `∈` is a set, a set-valued call, or a builtin. The `if` condition is optional.

## Operations

| Expression | Meaning |
|---|---|
| `S ∪ R`, `S + R` | union |
| `S ∩ R` | intersection |
| `S - R`, `S \ R` | difference |
| `S_1` | an element of `S` (the smallest); used to take the only element of a one-element set |
| `∪_i U_i`, `∪_(i ∈ T) N(i)`, `∪_(i=a)^b U_i` | union over an index (same forms as [`∑`](Summations)) |
| `\|S\|` | number of elements |
| `min(S)`, `max(S)` | smallest and largest element of a set of scalars |
| `i ∈ S`, `i ∉ S`, `(i, j) ∈ E` | membership, in conditions |
| `∑_(i ∈ S) …`, `∑_(i, j ∈ E) …` | sum over the elements (or pairs) |
| `sequence(U, s)` | a copy of the sequence of sets `U` with `s` appended |

A set of vectors can fill a matrix row by row, in sorted order: `d = {x_i for i ∈ S}` then `m_i,* = d_i`, at the top level or in a local function's `where` definitions (`d = {x_v - p̄ for v ∈ N}, m_i,* = d_i` in I❤️MESH's `point_cloud` example).

## Example: geodesic level sets (I❤️MESH)

```
GetNextLevel(U) = v - s where U_i ⊂ V,
s = ∪_i U_i,
v = VertexOneRing(s)

GetLevelSequence(U) = { sequence(U, next) if |next| ≠ 0
                        U otherwise where U_i ⊂ V,
next = GetNextLevel(U)
```

`GetLevelSequence` is recursive: each call adds the next ring of vertices until no new vertices remain.
