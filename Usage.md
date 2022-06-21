List of implemented features. `*` indicates matrix evaluation performed internally.

Unary operation
- `T()` : Transpose
- `Block()` : Submatrix (1)
- `DeleteRC()` : Submatrix(2)
- `Minor()` : Minor matrix _*_
- `Cofactor()` : Cofactor matrix _*_
- `cast_to()` : Casting matrix type

Binary operation
- Matrix addition
- Matrix subtraction
- Matrix multiplication (with Matrix, or Scalar) _*_

Matrix member method (These are not an expression)
- `zero()` : Zero matrix
- `identity()` : Identity matrix
- `gaussian_elem()` : Gaussian elimination
- `det()` : Determinant calcluation using `gaussian_elem()`
- `det2()` : Determinant calculation recursively
