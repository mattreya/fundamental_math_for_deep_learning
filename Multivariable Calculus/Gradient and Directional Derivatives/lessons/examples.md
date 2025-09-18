# Gradient and Directional Derivative Examples

## Gradient

Given a function `f(x, y) = x^2 + y^2`, the gradient `∇f` is:

`∇f = [∂f/∂x, ∂f/∂y] = [2x, 2y]`

At the point `(1, 2)`, the gradient is `∇f(1, 2) = [2, 4]`.

## Directional Derivative

The directional derivative of `f` at a point `(x, y)` in the direction of a unit vector `u = [u_x, u_y]` is given by `D_u f(x, y) = ∇f(x, y) · u`.

Given `f(x, y) = x^2 + y^2` and a unit vector `u = [1/√2, 1/√2]`, the directional derivative at the point `(1, 2)` is:

`D_u f(1, 2) = ∇f(1, 2) · u = [2, 4] · [1/√2, 1/√2] = 2/√2 + 4/√2 = 6/√2`
