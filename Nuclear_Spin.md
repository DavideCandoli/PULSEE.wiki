`Nuclear_Spin` is the package dedicated to the definition of the same-named class. Its instances represent full-fledged nuclear spins, equipped with their operator representations in cartesian and spherical components and other useful parameters.


### Class Nuclear_Spin

Atomic nuclei, which are the main physical systems investigated through NMR/NQR techniques, possess a spin or intrinsic angular momentum. As opposed to the orbital angular momentum, spin quantum numbers can take half-integer values

s = 1/2 1 2 5/2  ...

so that the multiplicity of their states can take both even and odd values.

The spin vector operator **I** can be expressed in different bases. Its cartesian components are denoted as I<sub>x</sub>, I<sub>y</sub>, I<sub>z</sub>, and obey the commutation relations

[[Wiki_Pictures/CommutationRelationAngularMomentum.png]]

The spherical components of **I** are indicated as I<sub>0</sub>, I<sub>+</sub> and I<sub>-</sub>, and are related to the cartesian basis through the following conversion rules

[[Wiki_Pictures/SphericalCartesianCoordinatesAM.png]]


#### Attributes

* `quantum_number`: `float`

  Half-integer spin quantum number.
  
* `d`: `int`

  Dimensions of the spin Hilbert space.
  
* `gyromagnetic_ratio`: `float`

  Gyromagnetic ratio of the nuclear spin measured in units of 10<sup>6</sup> s<sup>-1</sup> T<sup>-1</sup>. The gyromagnetic ratio is the constant of proportionality between the magnetic moment and the spin angular momentum of the nucleus.
  
  [[Wiki_Pictures/GyromagneticRatio.png]]
  
* `I`: `dict`

  Dictionary whose values are `Operator` objects representing the cartesian and spherical components of the spin.
  
  * `I['+']`: spin raising operator;
  
  * `I['-']`: spin lowering operator;
  
  * `I['x']`: spin x component;
  
  * `I['y']`: spin y component;
  
  * `I['z']`: spin z component;

  
#### Methods

* **`Nuclear_Spin(s=1, gamma=1)`**

  Constructs an instance of `Nuclear_Spin`.
  
  **Parameters**
  
  * `s`: `float`
  
    Spin quantum number. The constructor checks if it can be cast to `float` and then if it is a half-integer, and raises appropriate errors in case these conditions are not obeyed.
    
    Default value is `1`;
  
  * `gamma`: `float`
  
    Gyromagnetic ratio (in units of 10<sup>6</sup> s<sup>-1</sup> T<sup>-1</sup>). The constructor checks if it can be cast to `float`, and raises an appropriate error if it doesn't succeed.

  **Action**
  
  Assigns the passed argument `s` to the attribute `quantum_number`.
  
  Assigns the passed argument `gamma` to the attribute `gyromagnetic_ratio`.
  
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
  
  The initialised `Nuclear_Spin` object.
  
  **Raises**
  * `TypeError`, in two distinct cases:
    1. when the argument `s` cannot be cast to `float`;
    1. when the argument `gamma` cannot be cast to `float`.
  * `ValueError`, when the argument `s` is not a half-integer number (within a relative tolerance of 10<sup>-10</sup>).


* **`multiplicity()`**

  Returns the spin state multiplicity, namely `2*quantum_number+1`, cast to `int`.


* **`raising_operator()`**

  Returns an `Operator` object representing the raising operator I<sub>+</sub> of the spin, expressing its `matrix` attribute with respect to the basis of the eigenstates of I<sub>z</sub>. In order to do this, the following relation has been used

  [[Wiki_Pictures/RaisingLoweringOperator.png]]


* **`lowering_operator()`**

  Returns an `Operator` object representing the lowering operator I<sub>-</sub> of the spin, expressing its `matrix` attribute with respect to the basis of the eigenstates of I<sub>z</sub>.


* **`cartesian_operator()`**

  Returns a list of 3 `Observable` objects representing in the order the x, y and z components of the spin. The first two are built up exploiting their relation with the raising and lowering operators (see above), while the third is simply expressed in its diagonal form, since the chosen basis of representation is made up of its eigenstates.
  
  **Returns**
  
  * `[0]`: an `Observable` object standing for the x component of the spin;
  
  * `[1]`: an `Observable` object standing for the y component of the spin;

  * `[2]`: an `Observable` object standing for the z component of the spin;



  