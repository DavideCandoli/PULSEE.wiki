Nuclear_Spin is the package dedicated to the definition of the same-named class and its subclasses. The instances of `Nuclear_Spin` represent full-fledged nuclear spins, equipped with their operator representations in cartesian and spherical components and other useful parameters. The subclass `Many_Spins(Nuclear_Spin)`, on the other hand, allows to build up collections of two or more spins, provided with the operators for their total angular momentum.


### Class Nuclear_Spin

Atomic nuclei, which are the main physical systems investigated through NMR/NQR techniques, possess a spin or intrinsic angular momentum. As opposed to the orbital angular momentum, spin quantum numbers can take half-integer values

s = 1/2 1 3/2 2 5/2  ...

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
  
* `gyro_ratio_over_2pi`: `float`

  Gyromagnetic ratio (over 2 pi) of the nuclear spin measured in units of MHz/T. The gyromagnetic ratio is the constant of proportionality between the intrinsic magnetic moment and the spin angular momentum of a particle.
  
  [[Wiki_Pictures/GyromagneticRatio.png]]
  
* `I`: `dict`

  Dictionary whose values are `Operator` objects representing the cartesian and spherical components of the spin.
  
  * `I['+']`: spin raising operator;
  
  * `I['-']`: spin lowering operator;
  
  * `I['x']`: spin x component;
  
  * `I['y']`: spin y component;
  
  * `I['z']`: spin z component;

  
#### Methods

* **`Nuclear_Spin(s=1, gamma_over_2pi=1)`**

  Constructs an instance of `Nuclear_Spin`.
  
  **Parameters**
  
  * `s`: `float`
  
    Spin quantum number. The constructor checks if it is a half-integer, and raises appropriate errors in case this condition is not obeyed.
    
    Default value is 1;
  
  * `gamma_over_2pi`: `float`
  
    Gyromagnetic ratio over 2 pi (in units of MHz/T).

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
  `ValueError`, when the argument `s` is not a half-integer number (within a relative tolerance of 10<sup>-10</sup>).


* **`multiplicity()`**

  Returns the spin states' multiplicity, namely `2*quantum_number+1` (cast to `int`).


* **`raising_operator()`**

  Returns an `Operator` object representing the raising operator I<sub>+</sub> of the spin, expressing its `matrix` attribute with respect to the basis of the eigenstates of I<sub>z</sub>. In order to do this, the following relation has been used

  [[Wiki_Pictures/RaisingLoweringOperator.png]]


* **`lowering_operator()`**

  Returns an `Operator` object representing the lowering operator I<sub>-</sub> of the spin, expressing its `matrix` attribute with respect to the basis of the eigenstates of I<sub>z</sub>.


* **`cartesian_operator()`**

  Returns a list of 3 `Observable` objects representing in the order the x, y and z components of the spin. The first two are built up exploiting their relation with the raising and lowering operators (see the formulas above), while the third is simply expressed in its diagonal form, since the chosen basis of representation is made up of its eigenstates.
  
  **Returns**
  
  * `[0]`: an `Observable` object standing for the x component of the spin;
  
  * `[1]`: an `Observable` object standing for the y component of the spin;

  * `[2]`: an `Observable` object standing for the z component of the spin;


### Class Many_Spins(Nuclear_Spin)

Any composite quantum system possesses an intrinsic angular momentum represented by the sum of the individual spin operators of its parts. Notice, however, that each of the operators to be summed is in turn a tensor product of one of the individual spins and the identity operator related to the rest of the full system's Hilbert space. For example, the z component of the spin for a couple of nuclei is computed as

[[Wiki_Pictures/ManySpinSum.png]]

Following this rule, the constructor of the class `Many_Spins` computes and initialises the cartesian and spherical components of the total spin for a system of spins given as argument. Below you can find further details about the attributes and methods of this class.

#### Attributes

* `n_spins`: `int`

  Number of spins in the system.
  
* `spin` : list

  Set of the `Nuclear_Spin` objects representing each spin in the system.
  
* `d`: `int`

  Dimensions of the full Hilbert space of the system.
  
* `I`: `dict`

  Dictionary whose values are `Operator` objects representing the cartesian and spherical components of the spin, according to the key-value correspondence described above for the same-named attribute of class `Nuclear_Spin`.

#### Methods

* **`Many_Spins(*spins)`**

  Constructs an instance of `Many_Spins`.
  
  **Parameters**
  
  * `spins`: list
  
    List of the `Nuclear_Spin` objects which represent the spins in the system.

  **Action**
  
  Stores the `Nuclear_Spin` objects contained in the `spins` argument into the attribute `spin`, maintaining their original ordering.
  
  Initialises the attribute `d` with the product of each spin's dimensions `d`.
  
  Initialises the elements of the dictionary `I` from the corresponding attributes of its spin components by calling the method `many_spin_operator()`.

  **Returns**
  
  The initialised `Many_Spins` object.
  
* **`many_spin_operator(component)`**

  Returns the specified spherical or cartesian component of the spin operator of the `Many_Spins` system.
  
  **Parameters**
  
  * `component`: `str`
  
    Specifies which component of the overall spin is to be computed, following the key-value correspondence of the attribute `I` of `Nuclear_Spin`.
    
  **Returns**
  
  If `component = +, -`, an `Operator` object representing the corresponding spherical spin component is returned.
  
  If `component = x, y, z`, an `Observable` object representing the corresponding cartesian spin component is returned.
  
  
  
