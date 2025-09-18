# Eigenvalues and Eigenvectors Examples

## Finding Eigenvalues

To find the eigenvalues of a matrix `A`, we solve the characteristic equation `det(A - λI) = 0`, where `λ` represents the eigenvalues and `I` is the identity matrix.

Given a matrix `A = [[2, 1], [1, 2]]`:

`A - λI = [[2-λ, 1], [1, 2-λ]]`

`det(A - λI) = (2-λ)(2-λ) - 1*1 = λ^2 - 4λ + 3 = 0`

Solving for `λ`, we get `(λ-3)(λ-1) = 0`, so the eigenvalues are `λ = 3` and `λ = 1`.

## Finding Eigenvectors

For each eigenvalue, we solve the equation `(A - λI)v = 0` to find the corresponding eigenvector `v`.

For `λ = 3`:

`[[2-3, 1], [1, 2-3]]v = [[-1, 1], [1, -1]]v = 0`

This gives us the equation `-x + y = 0`, so `x = y`. The eigenvector is of the form `[x, x]`, for example `[1, 1]`.

For `λ = 1`:

`[[2-1, 1], [1, 2-1]]v = [[1, 1], [1, 1]]v = 0`

This gives us the equation `x + y = 0`, so `x = -y`. The eigenvector is of the form `[x, -x]`, for example `[1, -1]`.
