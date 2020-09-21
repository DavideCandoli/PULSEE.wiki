`Many_Body` is the package dedicated to the functions which extend the formalism introduced in file `Operator.py` in order to include the representation of many-body systems.

### Functions

* **`tensor_product_operator(A, B)`**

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
  
* **`partial_trace(operator, subspaces_dimensions, index_position)`**

  Returns the partial trace of an operator over the specified subspace of the Hilbert space.
    
  **Parameters**

  * `operator`: `Operator`
  
    Operator to be sliced through the partial trace operation.
    
  * `subspaces_dimensions`: list
  
    List of the dimensions of the subspaces whose direct sum is the Hilbert space where `operator` acts. In particular, if the list refers to the following generic subspaces:
    
    [[Wiki_Pictures/ListSubspaceDimensions.png]]
    
    then the matrix representation of the given `operator` argument must be expressed in the following basis:
    
    [[Wiki_Pictures/MatrixToBePartialTraced.png]]
    
  * `index_position`: `int`
  
    Indicates the subspace over which the partial trace of `operator` is to be taken by referring to the corresponding position along the list `subspace_dimensions`.

  **Returns**
  
  There are 3 possibilities:
  1. If `operator` belongs to type `Density_Matrix`, the function returns a `Density_Matrix` object representing the desired partial trace;
  1. If `operator` belongs to type `Observable`, the function returns a `Observable` object representing the desired partial trace;
  1. Otherwise, the function returns a generic `Operator` object representing the desired partial trace.