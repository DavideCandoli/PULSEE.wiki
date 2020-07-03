`Many_Body` is the package dedicated to the functions which extend the formalism introduced in file `Operator.py` in order to include the representation of many-body systems.

### Functions

* **`Tensor_Product_Operator(A, B)`**

  Returns the tensor product of two operators.
  
  The matrix of the tensor product is expressed in the basis set made up of the products of the basis vectors of the two factors in the way that follows:
  
  [[Wiki_Pictures/OperatorTensorProduct.png]]
  
  **Parameters**

  * `A`: `Operator`
  
    Left factor in the product.
    
  * `B`: `Operator`
  
    Right factor in the product.

  **Returns**

  First, the function fills in the elements of a square array of dimensions d<sub>A</sub>xd<sub>B</sub> following the rule implicitly provided by the formula above.
  
  Then, there are 3 possibilities:
  1. If both `A` and `B` belong to type `Density_Matrix`, the function returns a `Density_Matrix` object initialised with such a matrix;
  1. If both `A` and `B` belong to type `Observable`, the function returns an `Observable` object initialised with such a matrix;
  1. Otherwise, the function returns a generic `Operator` object initialised with such a matrix.