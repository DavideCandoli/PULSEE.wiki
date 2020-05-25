`Nuclear_Spin` is the package dedicated to the definition of the same-named class. Its instances represent full-fledged nuclear spins, equipped with their Operator representations in cartesian and spherical components and other useful parameters.


### Class Nuclear_Spin

Atomic nuclei, which are the main physical systems investigated through NMR/NQR techniques, possess a spin or intrinsic angular momentum. As opposed to the orbital angular momentum, spin quantum numbers can take half-integer values

s = 1/2 1 2 5/2  ...

so that the multiplicity of their states can take both even and odd values.

The spin vector operator **I** can be expressed in different bases. Its cartesian components are denoted as I<sub>x</sub>, I<sub>y</sub>, I<sub>z</sub>, and obey the commutation relations

[[Wiki_Pictures/CommutationRelationAngularMomentum.png]]

The spherical components of **I** are indicated as I<sub>0</sub>, I<sub>+1</sub> and I<sub>-1</sub>, and they are related to the cartesian basis through the following conversion rules

[[Wiki_Pictures/SphericalCartesianCoordinatesAM.png]]


#### Attributes

* `quantum_number`

  Half-integer `float` representing the spin quantum number.
  
* `d`

  `int`, indicating the dimensions of the spin Hilbert space.
  
* `I`

  Dictionary whose values are Operator objects representing the cartesian and spherical components of the spin.
  
  * `I['+']`: spin raising operator;
  
  * `I['-']`: spin lowering operator;
  
  * `I['x']`: spin x component;
  
  * `I['y']`: spin y component;
  
  * `I['z']`: spin z component;

  
#### Methods

* **`Nuclear_Spin(s=1)`**

  Constructs an instance of `Nuclear_Spin`.
  
  **Parameters**
  
  * `s`: `float`, interpreted as the spin quantum number. The constructor checks that it can be cast to float and in this case if it is a half-integer, and raises appropriate errors in case these conditions are not obeyed.
  
  **Action**
  
  Assigns the passed argument to the attribute `quantum_number`.
  
  Initialises the attribute `d` with the method `multiplicity()` (see below).
  
  Initialises the elements of the dictionary `I` using the methods described later, according to the following correspondence.
  
  | `I`  | Method                    |
  | ---  | ------------------------- |
  | `x`  | `cartesian_operator()[0]` |
  | `y`  | `cartesian_operator()[1]` |
  | `z`  | `cartesian_operator()[2]` |
  | `+`  | `raising_operator()`      |
  | `-`  | `lowering_operator()`     |

  **Returns**
  
  The initialised Nuclear_Spin object.
  
  **Raises**
  * `TypeError`, when the argument `s` cannot be cast to `float`;
  * `ValueError`, when the argument `s` is not a half-integer number.
  

* **`multiplicity()`**

  Returns the spin state multiplicity, namely 2*`quantum_number`+1.
  
  
* **`raising_operator()`**

  Returns the raising operator of the spin, built up using its action on the eigenstates of the z component of the spin.
  
  [[Wiki_Pictures/RaisingLoweringOperator.png]]
  
* **`lowering_operator()`**
  
  Returns the lowering operator of the spin, built up using its action on the eigenstates of the z component of the spin (see above).
  
  
  
  
  