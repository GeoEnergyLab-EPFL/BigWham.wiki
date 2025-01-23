- Griffith Crack (2D)
```julia
# Julia code blocks use ##
## %%
using Pkg
Pkg.add("Plots")
Pkg.add("PyCall")
Pkg.add("LinearAlgebra")
Pkg.add("SparseArrays")
Pkg.add("LaTeXStrings")

## %%
using PyCall
using LinearAlgebra
using SparseArrays
using Plots
using LaTeXStrings

## %% # Add Python path for the bigwham4py module
home = ENV["HOME"]
sys = pyimport("sys")
custom_module_path = home * "/geolab/BigWham/build/interfaces/python"
push!(sys."path", custom_module_path)
BEMatrix = pyimport("bigwham4py").BEMatrix

## %% Material properties
G = 1.0;
nu = 0.25;
E = (2 * G) * (1 + nu);


## %% Mesh
a = 10;
nelts = 10000;
coor1D = LinRange(-a, a, nelts + 1);
coor = hcat(coor1D, zeros(nelts + 1));
conn = [i + j for i in 0:nelts-1, j in 0:1];

## Hmatrix
# H-matrix parameter
max_leaf_size = 100
eta = 3.0
eps_aca = 1.e-4

kernel = "2DS0-H"
elas_prop = [E, nu]
num_threads = 8
h = BEMatrix(kernel, coor, conn, elas_prop, max_leaf_size, eta, eps_aca, num_threads)

## Test hmat matvec timing
dd = rand(h.shape[2]);
num_iter = 10000
# Timing the loop
total_time = @elapsed begin
    for i in 1:num_iter
        h._matvec(dd)
    end
end

println("Total time for $num_iter iterations: $total_time seconds")



## # get augmented collocation points
col_pts_aug = zeros(size(conn)[1] * 2, 2)
c = 1
col_pts_aug[c, :] = coor[1, :]
c += 1
for i in 2:size(coor, 1) - 1
    col_pts_aug[c, :] = coor[i, :]
    c += 1
    col_pts_aug[c, :] = coor[i, :]
    c += 1
end
col_pts_aug[c, :] = coor[end, :]

## # shear slip, Mode-II
col_pts = h.getMeshCollocationPoints()
pre_fac = 2 * (1-nu) / G
dd = zeros(size(col_pts))
r = vec(norm.(eachrow(col_pts)))
c = a / 2
dd[:, 1] = pre_fac .* sqrt.(abs.(c^2 .- r.^2))
fl = r .> c
dd[fl, 1] .= 0.0
ms = 1
plot(col_pts[:, 1], dd[:, 1], line=(:dash, :blue), label=L"\delta", markersize=ms)

t = -reshape(h._matvec(vec(dd)), size(dd))
plot!(col_pts[:, 1], t[:, 1], line=(:solid, :magenta), label=L"\tau - \tau_\infty = -H \cdot \delta", markersize=ms)
xlabel!("x")
ylims!(-2.5,10)

# hline!([0], color=:black, linewidth=0.5)

## opening mode, Mode-I
col_pts = h.getMeshCollocationPoints()
dd[:, 2] = pre_fac .* sqrt.(c^2 .- r.^2)
dd[fl, 2] = 0.0
plot(col_pts[:, 1], dd[:, 2], line=(:dash, :green), label=L"w", markersize=ms)
t = -reshape(h * dd[:], size(dd))
plot!(col_pts[:, 1], t[:, 2], line=(:solid, :yellow), label=L"\sigma-\sigma_\infty = -H\, w ", markersize=ms)
xlabel!("x")
hline!([0], color=:black, linewidth=0.5)
legend()

# Solve linear system
t = ones(size(h, 1))
t[1:2:end] .= 0.0
d = gmres(h, t, tol=1e-6)[1]

dd_numeric = reshape(d, (:, 2))
plot(r, dd_numeric, line=(:dash))


```
