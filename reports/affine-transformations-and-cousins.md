# Affine Transformations (and Cousins)

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [peter_d_sherman](https://news.ycombinator.com/user?id=peter_d_sherman) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51001414) |
| **Posted** | Tue, 22 Dec 2026 03:29:40 GMT |

## Link
http://www.leptonica.org/affine.html

## Article Preview
[Leptonica Home Page] Affine transformations (and cousins) Updated: Aug 23, 2022 What is an affine transformation? How are affine transformations implemented? Some related transforms Shearing an image What is an affine transformation? An affine transformation is the most general linear transformation on an image: x' = a*x + b*y + c (1) y' = d*x + e*y + f or in (transposed) matrix notation: [x' y'] = [x y 1]T (2) where T is a 3x2 matrix of coefficients: T = [a d b e (3) c f] There are a couple of ways this can be visualized geometrically. If you look at a two-dimensional surface (coordinate system) from a great distance with arbitrary orientation in the third dimension, you will see that any object in the two-dimensional surface appears to be distorted by a combination, in general, of translation, shear and scaling. So an affine transformation takes any coordinate system in a plane into another coordinate system that can be found from such a projection. Under affine transformation, para

---
_Auto-generated · Tue, 22 Dec 2026 03:34:19 GMT_
