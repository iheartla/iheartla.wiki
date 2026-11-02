(This page follows the I❤️MESH paper, which calls the extended I❤️LA language *H❤️rtLang*. For every change since the I❤️LA paper, see [Language changes since 2021](Language-Changes-Since-2021); for reference, see [Mesh Modules](Mesh-Modules), [Derivatives](Derivatives), [Functions](Functions), and [Sets](Sets).)

We substantially enhanced H❤️rtLang with functionality to support a variety of practical mesh processing applications.

# Automatic Differentiation
Many geometry processing algorithms involve optimization over energies defined on meshes. We extended H❤️rtLang with support for taking first and second derivatives (gradients and Hessians) of expressions. These derivatives can be with respect to scalar, vector, or matrix types—or sequences thereof. To do this, H❤️rtLang applies automatic differentiation. Many automatic differentiation libraries require users to vectorize their variables, in the sense of enumerating them as a sequence. I❤️MESH automates this vectorization for users. The resulting gradient or Hessian dimensions are determined by the total dimensions of the vectorized parameters. The precise enumeration is arbitrary—we use memory storage order—and opaque to users. To allow users to make use of these gradients and Hessians in further algebraic ex- pressions, such as taking a step along the gradient direction, I❤️MESH exposes its generalized vectorization operator vec and inverse vec⁻¹. For example, the following I❤️MESH code takes a gradient descent step (line 12) towards minimizing the unweighted Laplacian of edge positions subject to a data term:
``` 
1  ElementSets from MeshConnectivity 
2  Vertices from FundamentalMeshAccessors(M)
3  vec, vec⁻¹ from linearalgebra
4  
5  M:FaceMesh
6  V, E, F = ElementSets( M )
7  x_i ∈ ℝ³
8  y_i ∈ ℝ³
9  L = 1/|E| ∑_(e ∈ E) ‖x_i-x_j‖² where i,j = Vertices(e)
10 D = 1/|V| ∑_(v ∈ V) ‖x_v-y_v‖²
11 g = ∂(L+D)/∂x
12 `x'` = vec⁻¹_x( vec(x) - 0.1g )
```

# Naming Enhancements
For mesh-related functions, it is common to use the same function name with different parameter types. For example, the Vertices function retrieves the endpoints of an edge, the three vertices of a triangle, or the four vertices of a tetrahedron. We extended H❤️rtLang with support for function overload- ing based on parameter types. This support is based on H❤️rtLang’s type system, not the backend language. This is important, since H❤️rtLang’s element sets have the same C++ type in the generated code and Python does not support type-based function overloading at all. We also extended H❤️rtLang to support passing parameters as subscripts. This notation appears commonly in the literature, as in the Equation’s 𝜃.

Practitioners often have preferred names and notations for their functions. In support of this, we extended H❤️rtLang to allow renaming symbols when importing them from a module. For example, the following snippet shortens a function name for more concise expressions.
```
NextVerticeInFace as next from Neighborhoods(M)
```
This example renames a long yet clear name NextVerticeInFace into the short and ambiguous name next. (In the current compiler, renaming works for builtin packages such as `trigonometry`, but code generated with a renamed symbol from an I❤️LA module such as `Neighborhoods` fails.) Authors often prefer short names in mathematical expressions—even single letters—with verbal descriptions in the text.


# Scope and Recursion
We extended H❤️rtLang to support locally scoped variable definitions for summations and functions. H❤️rtLang’s def-use analysis allows these definitions to be written in author-preferred order. We also added support for recursion. Together, these features allow for functional programming.

# Improved Set Functionality
H❤️rtLang allows users to define sets by filtering other sets with expressions and perform algebraic manipulations like unions and intersections. For example, the following expression collects vertices in the one ring closer than a threshold 𝑑 :
```
S = {j for j ∈ VertexOneRing(i) if ‖x_i - x_j‖² < d}
```
