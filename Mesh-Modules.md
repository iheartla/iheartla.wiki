I❤️MESH represents a mesh by its **element sets** (vertices `V`, edges `E`, faces `F`, cells `C`) and its **boundary matrices**. Neighborhood functions are written in I❤️LA itself on top of these. This page is a reference; see [A quick example](A-quick-example) and [Language features](Language-features) for an introduction.

```
ElementSets from MeshConnectivity
Faces, NeighborVerticesInFace from Neighborhoods(M)
arccos from trigonometry
M ∈ FaceMesh
V, E, F = ElementSets(M)
x_i ∈ ℝ³
K(v) = 2π - ∑_(f ∈ Faces(v)) θ_v,f where v ∈ V
θ_i,f = arccos((x_j-x_i)⋅(x_k-x_i)/(‖x_j-x_i‖ ‖x_k-x_i‖))
where i ∈ V, f ∈ F, j, k = NeighborVerticesInFace(f, i)
```

## Types

| Type | Meaning |
|---|---|
| `EdgeMesh` | vertices and edges (a graph or point cloud): `V, E = ElementSets(M)` |
| `FaceMesh` | triangle or polygon mesh: `V, E, F = ElementSets(M)` |
| `CellMesh` | tetrahedral mesh: `V, E, F, C = ElementSets(M)` |
| `VertexSet`, `EdgeSet`, `FaceSet`, `CellSet` | a set of elements of one dimension |
| `CellularSet` | a set of elements of mixed dimensions (a tuple of the four sets above) |

Element sets are sets of integer indices, but sets of different dimensions are different types, and each remembers the mesh it came from (its *owner*).
Declaring `v ∈ V` (or `G ⊂ F`) makes `v` a vertex (or `G` a face set) of that mesh. Passing an element of another mesh, or of the wrong dimension, is a compile-time error. Membership in a subset is checked at run time.
An integer can also be declared an element with an attribute: `i ∈ ℤ vertices` (`edges`, `faces`).

## `MeshConnectivity` (builtin)

| Function | Result |
|---|---|
| `ElementSets(M)` | the element sets, as above |
| `BoundaryMatrices(M)` | signed boundary matrices `∂⁰` (\|V\|×\|E\|), `∂¹` (\|E\|×\|F\|), and for a `CellMesh` `∂²` (\|F\|×\|C\|) |
| `UnsignedBoundaryMatrices(M)` | their absolute values (for adjacency queries) |
| `IndicatorVector(S)` | a sparse 0/1 column vector for the element set `S` |
| `NonZeros(x)` | the set of indices of `x`'s nonzero entries |

Convert an integer set back to an element set with `vertexset(…)`, `edgeset(…)`, `faceset(…)`, `cellset(…)`, and build a mixed set with `CellularSet(Vs, Es, Fs)`.
For example, from `Neighborhoods.hlang`:

```
VertexOneRing(v) = vertexset(NonZeros(`B⁰` (`B⁰ᵀ` IndicatorVector({v})))) - {v} where v ∈ V
```

## Modules written in I❤️LA

Each takes the mesh as its argument, e.g. `VertexOneRing from Neighborhoods(M)`. A module also exports what it imports, so `Faces from Neighborhoods(M)` works.
Functions are [overloaded](Functions) by the type of their arguments.

| Module | Mesh | Functions |
|---|---|---|
| `FundamentalMeshAccessors` | `FaceMesh` | `Vertices`, `Edges`, `Faces` |
| `FundamentalPolygonAccessors` | `FaceMesh` | `Vertices`, `Edges`, `Faces` (polygons) |
| `FundamentalTetrahedronAccessors` | `CellMesh` | `Vertices`, `Edges`, `Faces`, `Cells` |
| `FundamentalPointCloudAccessors` | `EdgeMesh` | `Vertices`, `Edges` |
| `Neighborhoods` | `FaceMesh` | `VertexOneRing`, `EdgeIndex`, `FaceIndex`, `NeighborVerticesInFace`, `NextVerticeInFace`, `OrientedVertices`, `OppositeVertices`, `OppositeFaces`, `OrientedOppositeFaces`, `Diamond` |
| `PolygonNeighborhoods` | `FaceMesh` | `VertexOneRing`, `EdgeIndex`, `FaceIndex`, `NeighborVerticesInFace`, `NextVerticeInFace`, `OrientedVertices` |
| `TetrahderonNeighborhoods` (sic) | `CellMesh` | `VertexOneRing`, `EdgeIndex`, `FaceIndex`, `NeighborVerticesInFace`, `NextVerticeInFace`, `OrientedVertices` |
| `PointCloudNeighborhoods` | `EdgeMesh` | `VertexOneRing`, `EdgeIndex` |

The accessors are overloaded by dimension:
`Vertices(f)` is the vertices of face `f`, `Edges(v)` the edges incident on vertex `v`, `Faces(e)` the faces containing edge `e`; each also accepts a set of elements (`Vertices(G)` with `G ⊂ F`) or a `CellularSet` (then it selects the elements of that dimension).

| Neighborhood function | Result |
|---|---|
| `VertexOneRing(v)` | the vertices adjacent to `v` (or to any vertex of a vertex set) |
| `EdgeIndex(i, j)` | the edge between vertices `i` and `j` |
| `FaceIndex(i, j, k)` | the face with vertices `i, j, k` |
| `NeighborVerticesInFace(f, v)` | the two other vertices of `f`, in counterclockwise order after `v` |
| `NextVerticeInFace(f, v)` | the vertex after `v` in `f` |
| `OrientedVertices(f)` | the vertices of `f` (or of cell `c`) in orientation order |
| `OppositeVertices(e)`, `OppositeVertices(i, j)` | the vertices opposite edge `e` (or `ij`) in its two faces |
| `OppositeFaces(e)`, `OrientedOppositeFaces(i, j)` | the two faces on either side of an edge |
| `Diamond(e)` | `CellularSet(Vertices(e), {e}, Faces(e))` |

## Calling generated code

* **Python:** the generated NumPy code does `from triangle_mesh import *`; put `iheartla/mesh/Python` on the path and pass `TriangleMesh(F)` (an n×3 face or n×4 tetrahedron index array, 0-based) as the mesh.
* **C++:** include `iheartla/mesh/Cpp/include`; build `iheartmesh::TriangleMesh M(F)` and pass `iheartmesh::FaceMesh(M.bm1, M.bm2)` (see [A quick example](A-quick-example)).
* **MATLAB:** a runtime is in `iheartla/mesh/MATLAB`, but MATLAB mesh output is less tested than NumPy and C++.
