I❤️LA computes first derivatives (gradients) and Hessians by automatic differentiation:
[autograd](https://github.com/HIPS/autograd) in the NumPy output and the [autodiff](https://github.com/autodiff/autodiff) library (reverse mode) in the C++ output. MATLAB output does not support derivatives.

```
sin from trigonometry
A = x ⋅ x + sin(x_1)
G = ∂A/∂x              : gradient, a 3-vector
H = ∂²A/∂x²            : Hessian, a 3×3 matrix
f(y) = y ⋅ y where y ∈ ℝ^3
K = ∂²f(x)/∂x²         : the Hessian of a local function's value
where
x ∈ ℝ^3
```

## Rules

* The numerator should be a scalar. The variable (the denominator) must be a parameter of the program, not a defined symbol: a scalar, vector, matrix, or sequence (`x_i ∈ ℝ³`).
* Both `∂f/∂x` and `∂/∂x f` are accepted. `∂²f/∂x²` is a second derivative.
* A derivative with respect to a vector, matrix, or sequence flattens that variable into one vector (in memory order). A gradient with respect to `x_i ∈ ℝ³` with `n` elements is a `3n`-vector and the Hessian is `3n × 3n`.
* Mixed second derivatives (`∂²f/∂x∂y`) and second derivatives of non-scalars are errors.
* Derivatives see through local functions, sums, piecewise definitions, and other definitions. The compiler recomputes the program with the variable as the differentiation input.

## Using flattened derivatives

`vec` and its inverse, from `linearalgebra`, convert between a variable and its flattened form. `vec⁻¹_x(v)` (or `inversevec(x, v)`) reshapes the vector `v` to `x`'s shape.
A gradient-descent step from the I❤️MESH paper:

```
ElementSets from MeshConnectivity
Vertices from FundamentalMeshAccessors(M)
vec, vec⁻¹ from linearalgebra
M ∈ FaceMesh
V, E, F = ElementSets(M)
x_i ∈ ℝ³
y_i ∈ ℝ³
L = 1/|E| ∑_(e ∈ E) ‖x_i - x_j‖² where i, j = Vertices(e)
D = 1/|V| ∑_(v ∈ V) ‖x_v - y_v‖²
g = ∂(L+D)/∂x
`x'` = vec⁻¹_x(vec(x) - 0.1g)
```

A Hessian can be passed through a function parameter, for example a projection to positive semi-definite: `H = ∑_(i ∈ C) psd(∂²S_i(x)/∂x²)` with `psd ∈ ℝ^(p×p) → ℝ^(p×p) sparse`.

## Other derivative notation

| Notation | Status |
|---|---|
| `𝕕f/𝕕x` | total derivative; same rules as `∂` |
| `∫_a^b f 𝕕t`, `∫_[a,b] f 𝕕t` | integral; the variable of integration uses `𝕕` (`∂t` is no longer accepted) |
| `∇f`, `∇_x f`, `∇⋅v`, `Δf` | gradient, divergence, Laplacian: parse and typeset, but do not generate code yet |
