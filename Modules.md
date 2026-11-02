An I❤️LA program compiles to one **module**: a class (Python) or struct (C++) whose constructor takes the program's parameters, with one field per definition and one method per [local function](Functions).
A program can import symbols from builtin packages, from the builtin mesh modules, and from other I❤️LA files.

An import is one line, conventionally at the top of the file (it may appear anywhere):

```
names from package
names from module(arguments)
```

## Builtin packages

```
sin, cos from trigonometry
* from trigonometry             : everything in the package
sin as s from trigonometry      : renamed; use s(x)
svd, vec, vec⁻¹ from linearalgebra
```

The packages and their functions are listed on [Builtin Functions](Builtin-Functions).
The paper's syntax, `from trigonometry: sin, cos`, is no longer accepted.

## Other I❤️LA files

A program can import the definitions and local functions of another file, passing that file's parameters as arguments.
The arguments are matched **by position, in the order the imported file declares its parameters**.
For example, given `spring.ihla`:

```
E = k(‖p - q‖ - l)²
f(t) = t E where t ∈ ℝ
where
p ∈ ℝ^3
q ∈ ℝ^3
k ∈ ℝ: stiffness
l ∈ ℝ: rest length
```

another file in the same directory can use `E` and `f` with its own symbols. Here `p`, `q`, `k`, `l` are `a`, `b`, `s`, `r`:

```
E, f from spring(a, b, s, r)
F = 2E
G = f(10)
where
a ∈ ℝ^3
b ∈ ℝ^3
s ∈ ℝ
r ∈ ℝ
```

* The compiler looks for `<name>.hlang` among the builtin modules, then `<name>.hlang` and `<name>.ihla` in the importing file's directory.
* Every parameter of the imported module must be passed. Arguments are names (not expressions) defined or declared in the importing program.
* Renaming with `as` currently works only for builtin packages. Renaming a symbol imported from a file compiles, but the generated code fails.
* [H❤️rtDown](https://github.com/iheartla/heartdown) compiles each *context* of a paper as one such module, so one section of a paper can import from another.

## Mesh modules

`MeshConnectivity` is builtin. The others (`Neighborhoods`, `FundamentalMeshAccessors`, and so on) are I❤️LA files shipped with the compiler (`iheartla/mesh/*.hlang`) that take a mesh as their parameter:

```
ElementSets from MeshConnectivity
Faces, VertexOneRing from Neighborhoods(M)
M ∈ FaceMesh
```

See [Mesh Modules](Mesh-Modules).
