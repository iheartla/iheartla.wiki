The [I❤️LA paper](https://iheartla.github.io/) (SIGGRAPH Asia 2021) describes the language as of v1.0 (May 2021).
Two follow-up projects then extended it a lot:

* **H❤️rtDown: Document Processor for Executable Linear Algebra Papers** (SIGGRAPH Asia 2022) added out-of-order definitions, local functions, scoped `where` definitions, and importing from other I❤️LA files.
* **I❤️MESH: A DSL for Mesh Processing** (ACM TOG) added mesh types and modules, derivatives, function overloading, subscript parameters, renamed imports, recursion, and much richer sets. That paper calls the extended language *H❤️rtLang*. It is the same language and compiler, on the `mesh` branch.

This page lists every change since the paper, with a short example of each. Details are on the linked reference pages.
For a one-page summary of the whole language (meant as context for an LLM), see [LLM Reference](LLM-Reference).

## Program structure ([Basics](Basics))

| Change | Example |
|---|---|
| Statements may appear **in any order**. The compiler sorts definitions by def-use analysis. | `a = b + 1` then `b = 2` |
| Type declarations may appear anywhere, with or without a `where`/`given` header, and there can be several declaration blocks. | `A ∈ ℝ^(n×n)` on any line |
| **Destructuring** assigns several values from a function that returns several values (a tuple). | `V, E, F = ElementSets(M)`<br>`U, Σ, Vᵀ = svd(A)` |
| Several names can be declared at once. | `i, j ∈ V` |
| A declaration's description may follow a `:` (unchanged) and a `;` separates statements on one line. | `a ∈ ℝ: an angle; b ∈ ℝ` |
| `+=` adds to an earlier definition, or, when nothing defines the name yet, defines it (adding to zero). A name defined this way is not a parameter, even if it is declared. | `L_i,j += { w_i,j if (i,j) ∈ E`<br>`a += 2` |
| A `where` header may have its first declaration on the same line, and declarations may be separated by commas. `y = b + c` followed by `where b ∈ ℝ, c ∈ ℝ` (on the next line or the same one) defines `y` from the parameters `b` and `c`. Before, it made `y` a local function with no arguments. | `y = b + c`<br>`where b ∈ ℝ, c ∈ ℝ` |

## Local functions ([Functions](Functions))

Before, every function had to be a parameter (a callback). Now functions can be defined in I❤️LA:

```
f(x) = x² + 1 where x ∈ ℝ
y = f(3)
```

* Parameters are typed in the function's own `where` clause, after which more comma-separated **local definitions** may follow (in any order):
  ```
  θ(i, f) = arccos((x_j-x_i)⋅(x_k-x_i)/(‖x_j-x_i‖ ‖x_k-x_i‖)) where i ∈ V, f ∈ F,
  j, k = NeighborVerticesInFace(f, i)
  ```
* The body may be a piecewise `{ … if … / … otherwise` expression.
* Functions may use the program's parameters and definitions, and may call each other and themselves (**recursion**).
* **Subscript parameters**: `θ_i,f = …` or `aₘ(x) = …` declares a function whose subscripts are parameters. `θ_1,2`, `a_1(x)` and `a(1, x)` are all calls.
* **Overloading**: several definitions (or declarations) with the same name and different parameter types. The type checker picks one (I❤️LA's types, not the target language's).
* **Multiple return values**: `f(x) = tuple(x, 2x) where x ∈ ℝ`, and function types like `g ∈ ℝ → ℝ, ℝ`. Destructure them with `a, b = f(3)`.
* A parameter can be declared as a member or subset of a set: `x ∈ S`, `U ⊂ V`.
* Local functions become methods on the generated class or struct.
* A local function has at least one argument: a parameter in `( )` or `[ ]`, or a subscript (`f(x)`, `f[x]`, `f_x`, `fᵢ`). `f() = …` is an error, and `y = e where …` is a definition, not a function.

## Scoped definitions in sums ([Summations](Summations))

A summation may end in its own `where` with local definitions. Wrap it in parentheses to end the scope:

```
L = 1/|E| ∑_(e ∈ E) ‖x_i - x_j‖² where i, j = Vertices(e)
g(c) = (∑_(j ∈ S) (a + b c) where a, b = v_j) where c ∈ ℝ
```

## Summation and union ranges ([Summations](Summations))

| New form | Meaning |
|---|---|
| `∑_(i ∈ S) …` | over the elements of a set, or of a set-valued call such as `Faces(v)` |
| `∑_(i,j ∈ S) …` | over the pairs in a set of pairs |
| `∑_(i=1)^n …`, `∑_(i=a)^(b-1) …` | over an explicit integer range |
| `∪_i U_i`, `∪_(i ∈ T) N(i)`, `∪_(i=a)^b U_i` | union with the same index forms as `∑` |
| `∑_i -x_i` | a leading minus sign in the summand |

## Sets ([Sets](Sets))

* Set literals `{1, 2, 3}` and **set-builder** notation: `{x_i for i ∈ S if x_i > 0}`, `{x_i ∀ i ∈ S if …}`, or `{i | i ∈ S, i > 2}`.
* Set operations: `S ∪ R`, `S ∩ R`, difference `S - R` or `S \ R` (and `S + R` is a union). `S_1` is the smallest element (for one-element sets).
* Cardinality `|S|`; `min(S)` and `max(S)` of a set of scalars.
* Sets of vectors, matrices, and tuples containing them: `{ℝ^(3)}`, `{ℝ^(3×3)}`, `{ℝ^(3) × ℤ}`. (`{ℝ³}` is still a set of triples of reals.)
* `S ⊂ T` declares `S` a subset of the set `T`. `U_i ⊂ V` declares a sequence of subsets.
* `{ℤ} index` declares a set of indices.
* `sequence(U, s)` appends the set `s` to a copy of the sequence of sets `U`.

## Derivatives ([Derivatives](Derivatives))

Derivatives compile to code: **autograd** in NumPy and the **autodiff** library in C++.

```
G = ∂e/∂x          ← gradient (x may be a scalar, vector, matrix, or sequence)
H = ∂²e/∂x²        ← Hessian of a scalar e with respect to one variable
K = ∂²f(x)/∂x²     ← of a local function's value
```

* With respect to a vector, matrix, or sequence, the variable is flattened (`vec`). `vec` and `vec⁻¹_x(v)` / `inversevec(x, v)` from `linearalgebra` convert between the two:
  `` `x'` = vec⁻¹_x(vec(x) - 0.1g) ``.
* Mixed second derivatives (`∂²f/∂x∂y`) are rejected.
* `𝕕` is the total-derivative symbol (`𝕕f/𝕕x`). Integrals now write their variable with it: `∫_0^1 t² 𝕕t` (**this replaces `∂t`**, which is now a partial derivative).
* `∇f`, `∇_x f`, `∇⋅v` and `Δf` parse and typeset, but do not generate code yet.

## Modules and imports ([Modules](Modules))

| Change | Example |
|---|---|
| Import syntax is now `names from package` (the paper's `from package: names` is gone) | `sin, cos from trigonometry` |
| Import everything | `* from trigonometry` |
| Rename on import | `sin as s from trigonometry` |
| The constant `e` is imported | `e from trigonometry`, then `e^x` |
| Import from another I❤️LA file, passing it arguments for its parameters (positionally, in the order that file declares them) | `E_q from connection(q_g, q_h, m_g, m_h, ∠, λ_1, λ_2, t)` |
| Built-in mesh modules ([Mesh Modules](Mesh-Modules)) | `ElementSets from MeshConnectivity`<br>`Faces, VertexOneRing from Neighborhoods(M)` |

Module files are found next to the importing file as `<name>.hlang` or `<name>.ihla`. Each module compiles to a class or struct that the importing code instantiates.

## Types ([Data Types](Data-Types))

| Change | Example |
|---|---|
| `sparse` vectors | `ℝ^n sparse` |
| Tuple types | `t ∈ ℝ × ℝ^3` |
| Function types with several results | `g ∈ ℝ^3 → ℝ, ℝ^3` |
| Function parameters of set or tuple type | `N ∈ ℤ → {ℤ}` |
| Dimensions may be arithmetic | `x ∈ ℝ^(2n+1)`, `A ∈ ℝ^(n × n/2)` |
| A dimension may be the size of a vector, sequence or set | `x ∈ ℝ^(#a)` for `a_i ∈ ℝ`, `y ∈ ℝ^(#a+1)` |
| Mesh and mesh-element types | `M ∈ FaceMesh` (also `EdgeMesh`, `CellMesh`), `VertexSet`, `EdgeSet`, `FaceSet`, `CellSet`, `CellularSet` |
| Element attributes on integers | `i, v ∈ ℤ vertices` (also `edges`, `faces`) |
| A subscripted function parameter takes its subscripts as arguments | `D_i ∈ ℝ^3 → ℝ` means `D: ℤ × ℝ^3 → ℝ`, and `D_i(u_i)` calls `D(i, u_i)` |
| **Removed:** sequences of functions | `E_k: ℤ → ℤ` is no longer a sequence |

## Operators and builtins ([Operators](Operators), [Builtin Functions](Builtin-Functions))

| Change | Example |
|---|---|
| Moore–Penrose pseudo-inverse | `A⁺` |
| `min` and `max` of several values or of a set | `min(a, b, c)`, `max({x_i for i ∈ S})` |
| Optimization over several variables | `u, v = argmin_(u ∈ ℝ³, v ∈ ℝ) ‖u‖² + v²` |
| Unicode fractions | `½ ¼ ⅓ ⅔ ⅙ …` |
| More `linearalgebra` functions | `svd`, `vec⁻¹`/`inversevec` (the inverse of `vec`) |
| Powers by Unicode superscript letters | `xⁿ`, `Aᵏ` |
| `tuple(…)` and `sequence(…)` builtins | `tuple(ṽ, x̃)` |
| Conditions combine with `and`, `or`, and parentheses | `y = { 1 if a > 0 and (b > 0 or c > 0)` |
| An identity block `I` whose size nothing determines is an error (write `I_n`) | |
| Size: a vector's, sequence's or set's length, or a matrix's `(rows, cols)` | `n = #a`, `m, n = #A` |
| Division is real division, also of integers, and its result is real (in every backend; C++ used to truncate) | `7/2` is 3.5 for `i, j ∈ ℤ`, so are `1/2` and `i^(-1)` |
| A subscript must be an integer, so a quotient in a subscript is an error. A quotient in a dimension must divide exactly, checked at run time | `v_(i/2)` is an error; `x ∈ ℝ^(n/2)` checks that `n` is even |

## Identifiers ([Identifiers](Identifier), [Identifiers with Subscripts](Identifiers-with-Subscripts))

| Change | Example |
|---|---|
| A name may start with a word keyword | `sumd`, `expd` |
| ...but never with a symbol keyword (`π ℝ ℤ ∑ ⊂ ∈ # Δ ∇ 𝕕`), so these juxtapose | `πd` is `π⋅d` |
| Unicode subscript letters (subscript digits already worked) | `xᵢ`, `aₙ`, `θₘ` (`ₐ ₑ ₒ ₓ ₕ ₖ ₗ ₘ ₙ ₚ ₛ ₜ ᵢ ⱼ`) |
| Expression subscripts | `x_(i+1)`, `x_(bx_j)` |
| A backtick name may hold LaTeX, which typesets verbatim (as H❤️rtDown papers do) | `` `$\boldsymbol{u}_ε$` `` |

## In v1.0 already, but newly documented

These worked at the time of the paper, but this wiki didn't mention them:
`log₂`/`log_2`/`log₁₀`/`log_10`; `arcsin`-style and `ar…h` spellings and `cosh`/`acosh`; `null` and `orth` from `linearalgebra`;
`ℤ³`-style superscript sizes; `⎡ … ⎦` block-matrix delimiters and commas between entries; `==`, `!=`, `⩾`, `⩽` in conditions;
piecewise `{ … if …` definitions of any value (not only matrix elements), with an optional `otherwise`.

## Outputs (not language changes, but new since the paper)

* A **MacroMathJax** output, which H❤️rtDown's reader uses to link symbols to prose, and type and symbol metadata for each equation.
* The generated class or struct exposes every definition as a field and every local function as a method.
* `python -m iheartla` is the command line and GUI. The [web compiler](https://iheartla.github.io/iheartla/) runs the same compiler in the browser.

## Parsed but not working yet

These are in the grammar, but the compiler currently rejects them or generates broken code. Don't rely on them:
`with initial …` before an optimization, `f[x] = …` definitions, renaming (`as`) a symbol imported from an I❤️LA file (renaming builtin package functions works), and code for `∇` and `Δ`.
