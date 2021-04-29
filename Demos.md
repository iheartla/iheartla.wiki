| Formula   | I❤️LA input|   
|--- |---| 
|  <img src="assets/thumb_figure/thumb_pmp_32.png" alt="drawing" width="300"/>  | from trigonometry: sin, cos <br> \`x(θ, ϕ)\` = [Rcos(θ)cos(ϕ)<br> Rsin(θ)cos(ϕ)<br> Rsin(ϕ)]<br>where<br>ϕ ∈ ℝ : angle between 0 and 2π<br>θ ∈ ℝ : angle between -π/2 and π/2<br>R ∈ ℝ : the radius of the sphere| 
|  <img src="assets/thumb_figure/thumb_pmp_41.png" alt="drawing" width="300"/>  | \`xᵢ\` = T_\*,1 <br> \`xⱼ\` = T_\*,2 <br> \`xₖ\` = T_\*,3<br> \`n(T)\` = (\`xⱼ\`-\`xᵢ\`)×(\`xₖ\`-\`xᵢ\`)/‖(\`xⱼ\`-\`xᵢ\`)×(\`xₖ\`-\`xᵢ\`)‖<br> where<br> T ∈ ℝ^(3×3) | 
|  <img src="assets/thumb_figure/thumb_pmp_42.png" alt="drawing" width="300"/>  | \`n(v)\` = (∑_(i for i ∈ \`N₁(v)\`) α_i n(T_i))/‖∑_(i for i ∈ \`N₁(v)\`) α_i n(T_i)‖<br> where<br> T_i ∈ ℝ^(3×3)<br> α_i ∈ ℝ<br> \`N₁(v)\` ∈ {ℤ}<br> n: ℝ^(3×3) → ℝ^3 |
|  <img src="assets/thumb_figure/thumb_pmp_74.png" alt="drawing" width="300"/>  | \`E_LSCM\` = ∑_T A_T‖M_T v_T - [0 -1<br> 1  0] M_T u_T‖² <br> where <br> v_i ∈ ℝ^3 <br> u_i ∈ ℝ^3 <br> M_i ∈ ℝ^(2×3) <br> A_i ∈ ℝ |
|  <img src="assets/thumb_figure/thumb_convex_optimization_154.png" alt="drawing" width="300"/>  | ∑_i f_i²p_i - (∑_i f_i p_i)²<br> where<br> f_i ∈ ℝ<br>   p_i ∈ ℝ<br>   |
|  <img src="assets/thumb_figure/thumb_convex_optimization_208.png" alt="drawing" width="300"/>  | \`I(X;Y)\` = ∑_i ∑_j x_j p_i,j log_2(p_i,j/∑_k x_k p_i,k)<br> where<br> x ∈ ℝ^n<br> p ∈ ℝ^(n×m) |
|  <img src="assets/thumb_figure/thumb_convex_optimization_220.png" alt="drawing" width="300"/>  | \`L(x,v)\` = xᵀWx + ∑_i v_i(x_i²-1) <br> where <br> x ∈ ℝ^n <br> W ∈ ℝ^(n×n) <br> v ∈ ℝ^n |
|  <img src="assets/thumb_figure/thumb_convex_optimization_276.png" alt="drawing" width="300"/>  | min_(x ∈ ℝ^n) ∑_i ‖A_i x + b_i‖ + (1/2)‖x-\`x₀\`‖²<br> where<br> A_i ∈ ℝ^(m × n)  <br> \`x₀\` ∈ ℝ^n  <br> b_i ∈ ℝ^m   |
|  <img src="assets/thumb_figure/thumb_convex_optimization_384.png" alt="drawing" width="300"/>  | y_i = a_iᵀ x + w_i <br> x̂ = (∑_i a_i a_iᵀ)⁻¹ ∑_i y_i a_i<br> where<br> a_i ∈ ℝ^n: the measurement vectors  <br> w_i ∈ ℝ: measurement noise <br> x ∈ ℝ^n: original vector  |
|  <img src="assets/thumb_figure/thumb_convex_optimization_650.png" alt="drawing" width="300"/>  | [A⁻¹+A⁻¹BS⁻¹BᵀA⁻¹   -A⁻¹BS⁻¹<br>    -S⁻¹BᵀA⁻¹           S⁻¹]<br> where<br> A ∈ ℝ^(4×4) <br> B ∈ ℝ^(4×4) <br> S ∈ ℝ^(4×4)  |
|  <img src="assets/thumb_figure/thumb_convex_optimization_680.png" alt="drawing" width="300"/>  | [P₁  0 <br> 0   P₃][    L        0 <br>         P₃ᵀCP₂ᵀU⁻¹  -L̃][U  L⁻¹P₁ᵀB <br>                         0     Ũ   ][P₂   0 <br>                                     0    I₄] <br> where <br> P_i ∈ ℝ^(4×4)  <br> B ∈ ℝ^(4×4) <br> C ∈ ℝ^(4×4) <br> L ∈ ℝ^(4×4) <br> L̃ ∈ ℝ^(4×4) <br> U ∈ ℝ^(4×4) <br> Ũ ∈ ℝ^(4×4) |
|  <img src="assets/thumb_figure/thumb_anisotropic_elasticity_7.png" alt="drawing" width="300"/>  | \`∂²I₅/∂f²\` = 2[A₁,₁I₃  A₁,₂I₃  A₁,₃I₃ <br>               A₂,₁I₃  A₂,₂I₃  A₂,₃I₃<br>                A₃,₁I₃  A₃,₂I₃  A₃,₃I₃] <br> where <br> A ∈ ℝ^(3×3) |
|  <img src="assets/thumb_figure/thumb_anisotropic_elasticity_47.png" alt="drawing" width="300"/>  | from linearalgebra: tr <br> \`J₃\` = 1₃,₃<br> \`k_angle(Dₘ)\` = 3(sqrt(2)v)^(2/3)(7/4‖\`Dₘ\`‖_F^2-1/4tr(\`J₃\`\`Dₘ\`ᵀ\`Dₘ\`))⁻¹ <br> where <br> \`Dₘ\` ∈ ℝ^(3×3)  <br> v ∈ ℝ |
|  <img src="assets/thumb_figure/thumb_symmetric_objective_function_9.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_analytic_eigensystems_13.png" alt="drawing" width="300"/>  | \`T₁\` = 1/sqrt(2)U[0 0 0 <br>0 0 -1 <br>0 1 0]Vᵀ <br>where <br>U ∈ ℝ^(3×3) <br> V ∈ ℝ^(3×3) <br>  | 
|  <img src="assets/thumb_figure/thumb_plenoptic_modeling_22.png" alt="drawing" width="300"/>  | r̄ = v̄×ō <br> s̄ = ō×ū <br> n̄ = ū×v̄ <br> \`kᵣ\` = r̄⋅(\`C̄ₐ\`-V̄) <br> \`kₛ\` = s̄⋅(\`C̄ₐ\`-V̄) <br> \`kₙ\` = n̄⋅(\`C̄ₐ\`-V̄) <br> \`x(θ,v)\` =  (r̄⋅\`D_A\`(θ, v)+\`kᵣ\`δ(θ, v))/(n̄⋅\`D_A\`(θ, v)+\`kₙ\`δ(θ, v)) <br> \`y(θ,v)\` =  (s̄⋅\`D_A\`(θ, v)+\`kₛ\`δ(θ, v))/(n̄⋅\`D_A\`(θ, v)+\`kₙ\`δ(θ, v)) <br> where <br> v̄ ∈ ℝ^3 <br> ō ∈ ℝ^3 <br> ū ∈ ℝ^3 <br> V̄ ∈ ℝ^3 <br> \`C̄ₐ\` ∈ ℝ^3 <br> θ ∈ ℝ <br> v ∈ ℝ  <br> \`D_A\`: ℝ,ℝ → ℝ^3 <br> δ: ℝ,ℝ->ℝ  | 
|  <img src="assets/thumb_figure/thumb_morphable_model_5.png" alt="drawing" width="300"/>  | E = 1/\`σ_N\`²\`E_I\` + ∑_(j for j>1) α_j²/\`σ_S\`_j² + ∑_(j for j>1) β_j²/\`σ_T\`_j²  + ∑_j (ρ_j-ρ̄_j)²/\`σ_ρ\`_j² <br> where <br> \`σ_N\` ∈ ℝ <br> \`E_I\` ∈ ℝ <br> α_i ∈ ℝ <br> β_i ∈ ℝ <br> \`σ_S\`_i ∈ ℝ <br> \`σ_T\`_i ∈ ℝ <br> ρ_i ∈ ℝ <br> ρ̄_i ∈ ℝ <br> \`σ_ρ\`_i ∈ ℝ <br> ā_i ∈ ℝ  | 
|  <img src="assets/thumb_figure/thumb_course_registration.png" alt="drawing" width="300"/>  | min_(u ∈ ℝ^6) uᵀ(∑_i [x_i×n̂_i <br>                         n̂_i  ][(x_i×n̂_i)ᵀ n̂_iᵀ])u - 2uᵀ(∑_i [x_i×n̂_i <br>                                                                n̂_i  ]n̂_iᵀ(p_i-x_i)) + ∑_i(p_i-x_i)ᵀn̂_i n̂_iᵀ(p_i-x_i) <br> where <br> x_i: ℝ^3  <br> n̂_i: ℝ^3  <br> p_i: ℝ^3   | 
|  <img src="assets/thumb_figure/thumb_multi_frame_1.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_multi_frame_4.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_atlas_refinement_3.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_optimal_sampling_16.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_hand_modeling_3.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_delta_mush_1.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_least_square.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_course_parameterization.png" alt="drawing" width="300"/>  | s | 
|  <img src="assets/thumb_figure/thumb_course_curvature.png" alt="drawing" width="300"/>  | s | 

