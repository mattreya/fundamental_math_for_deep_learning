# Optimization Examples

## Finding Critical Points

To find the critical points of a function `f(x, y)`, we set the gradient `∇f` to zero.

Given `f(x, y) = x^2 + y^2 - 2x - 4y + 5`:

`∇f = [2x - 2, 2y - 4]`

Setting `∇f = [0, 0]`, we get `2x - 2 = 0` and `2y - 4 = 0`, which gives us the critical point `(1, 2)`.

## Second Derivative Test

To classify the critical point, we use the second derivative test. We compute the discriminant `D = f_xx * f_yy - (f_xy)^2`.

For `f(x, y) = x^2 + y^2 - 2x - 4y + 5`:

`f_xx = 2`, `f_yy = 2`, `f_xy = 0`

`D = 2 * 2 - 0^2 = 4`

Since `D > 0` and `f_xx > 0`, the critical point `(1, 2)` is a local minimum.
