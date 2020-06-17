The high-level tasks of the program are carried out by the functions defined in file `Simulation.py`, which are described in the following.


* **`Simulate_Evolution(spin_par, zeem_par, quad_par, mode, temperature, pulse_time, picture='RRF', RRF_par={'omega_RRF': 0, 'theta_RRF': 0, 'phi_RRF': 0}, initial_state = 'canonical', n_sample_points=10)`**

  Simulates the evolution of the density matrix of a nuclear spin under the action of an electromagnetic pulse in a NMR/NQR experiment.
  
  **Parameters**
  
  * `spin_par`: `dict`
  
    Map containing information about the nuclear spin under consideration. The keys and values required to this argument are shown in the table below.
  
    |           key          |         value        |
    |           ---          |         -----        |
    |   `'quantum number'`   | half-integer `float` |
    | `'gyromagnetic ratio'` |        `float`       |
  
  * `zeem_par`: `dict`
  
    Map containing information about the magnetic field interacting with the nuclear magnetic moment. The keys and values required to this argument are shown in the table below:

    |         key         |       value      |
    |         ---         |       -----      |
    |     `'theta_z'`     |      `float`     |
    |      `'phi_z'`      |      `float`     |
    | `'field magnitude'` | positive `float` |

    where `'theta_z'` and `'phi_z'` are the polar and azimuthal angles of the magnetic field with respect to the LAB system;

  * `quad_par`: `dict`
    
    Map containing information about the quadrupolar interaction between the nucleus and the EFG. The keys and values required to this argument are shown in the table below:
  
    |           key           |       value        |
    |           ---           |       -----        |
    |  `'coupling constant'`  |      `float`       |
    | `'asymmetry parameter'` | `float` in \[0, 1] |
    |       `'alpha_q'`       |      `float`       |
    |       `'beta_q'`        |      `float`       |
    |       `'gamma_q'`       |      `float`       |
    
    where `'coupling constant'` stands for the product e<sup>2</sup>qQ in the expression of the quadrupole term of the Hamiltonian, `'asymmetry parameter'` refers to the same-named property of the EFG, and `'alpha_q'`, `'beta_q'` and `'gamma_q'` are the Euler angles for the conversion from the system of the principal axes of the EFG tensor (PAS) to the LAB system.

  * `mode`: `pandas.DataFrame`
  
    Table of the parameters of each electromagnetic mode in the pulse. See the description of the same-named argument of the function `H_Multiple_Mode_Pulse` in page Hamiltonians for the details on the tabular organisation of these data;
  
  * `temperature`: `float`
  
    Temperature of the system (in kelvin);
  
  * `pulse_time`: `float`
  
    Duration of the pulse of radiation sent onto the sample (in microseconds).
  
  * `picture`: `string`
  
    Sets the dynamical picture where the density matrix of the system is evolved. May take the values:
    * `'IP'`, which sets the interaction picture;
    * `'RRF'` (or anything else), which sets the picture corresponding to a rotating reference frame whose features are specified in argument `RRF_par`.
    
    The default value is `RRF`.
    
  * `RRF_par`: `dict`
  
    Specifies the properties of the rotating reference frame where evolution is carried out when `picture='RRF'`. The details on the organisation of these data can be found in the description of function `RRF_Operator`.
    
  * `initial_state`: either string or `Density_Matrix`
  
    It can take the following values:
    1. `'canonical'`, which sets the density matrix of the system at time t=0 as the equilibrium (canonical) density matrix;
    1. Any `Density_Matrix` object, which is assigned directly to the density matrix at time t=0.
    
    Default value is `canonical`.
    
  * `n_sample_points`: `float`
  
    Counts (approximatively) the number of points per microsecond in which the time interval \[0, `pulse_time`] is sampled in the discrete approximation of the time-dependent Hamiltonian of the system.
    
    Default value is 10.
    
  **Action**
  
  Builds the objects associated with the nuclear spin under study and its unperturbed Hamiltonian (made up of the quadrupole and Zeeman contributions in the general case).
  
  Sets the density matrix of the system at the specified initial value and then evolves it under the action of the specified pulse (calling function `Evolve`). Evolution is carried out in the picture set by parameter `picture`.
  
  **Returns**
  
  The `Density_Matrix` object representing the density matrix evolved through a time `pulse_time` under the action of the specified pulse.
 
 
* **`Simulate_Transition_Spectrum(spin_par, zeem_par, quad_par, mode, pulse_time)`**

  Computes the spectrum of the transitions between the energy levels of a nuclear spin induced by the action of an electromagnetic pulse in a NMR/NQR experiment.

  **Parameters**
  
  * `spin_par`, `zeem_par`, `quad_par`, `mode`, `pulse_time`: analogous to the same-named parameters of function `Simulate_Evolution`.
    
  **Action**
  
  Builds the objects associated with the nuclear spin under study and its unperturbed Hamiltonian (made up of the quadrupole and Zeeman contributions in the general case).
  
  Computes the frequencies and the corresponding probabilities of the transitions between the eigenstates of the system due to the application of the specified pulse for a time `pulse_time`.
  
  **Returns**
  
  1. A list of the frequencies of transition;
  1. A list of the probabilities of transition, in the same order.
 

* **`Transition_Spectrum(spin, h_unperturbed, mode, T)`**

  Computes the spectrum of the transitions induced by the pulse of radiation specified by `mode` applied through a time `T`.
  
  **Parameters**
  
  * `spin`: `Nuclear_Spin`
  
    Spin under study;
  
  * `h_unperturbed`: `Operator`
  
    Unperturbed Hamiltonian of the system;
  
  * `mode`: `pandas.DataFrame`
  
    Table of the parameters of each electromagnetic mode in the pulse. See the description of the same-named argument of the function `H_Multiple_Mode_Pulse` in page Hamiltonians for the details on the tabular organisation of these data;
  
  * `T`: `float`
    
    Duration of the pulse.
  
  **Action**
  
  Diagonalises `h_unperturbed` and computes the frequencies of transitions between its eigenstates.
  
  Then, it determines the relative proportions of the probabilities of different transitions evaluating the quantity
  
  [[Wiki_Pictures/FermiGoldenRule.png]]
  
  for each pair of energy eigenstates.
  
  **Returns**
  
  1. The list of the frequencies of the transitions between the eigenstates of `h_unperturbed`.
  
  1. The list of the probabilities of the transitions between the eigenstates of `h_unperturbed`.
  
  The frequencies and probabilities located in the same position in the list refer to the same transition.
  
  
* **`Plot_Transition_Spectrum(frequencies, probabilities, save=False, name='TransitionSpectrum', destination='')`**

  Plots the transition probabilities as a function of the corresponding frequencies.
  
  **Parameters**
  
  * `frequencies`: list
  
    Frequencies of the transitions.
    
  * `probabilities`: list
  
    Probabilities of the transitions.
    
  * `save`: `bool`
  
    When `False`, the plotted graph will not be saved on disk. When `True`, it will be saved with the name passed as `name` and in the directory passed as `destination`.
    
    Default value is `False`.
    
  * `name`: string
  
    Name with which the graph will be saved.
    
    Default value is `'TransitionSpectrum'`.
    
  * `destination`: string
  
    Path of the directory where the graph will be saved (starting from the current directory). The name of the directory must be terminated with a slash /.
    
    Default value is the empty string (current directory).
    
  **Action**
  
  Generates a graph with the frequencies of transition on the x axis (in MHz) and the probabilities on the y axis (in arbitrary units).
  
  [[Wiki_Pictures/TransitionSpectrum.png]]


* **`RRF_Operator(spin, RRF_par)`**

  Returns the operator for the change of picture equivalent to moving to the RRF.
  
  **Parameters**
  
  * `spin`: `Nuclear_Spin`
  
    Spin under study;
  
  * `RRF_par`: `dict`
  
    Specifies the properties of the rotating reference frame. The keys and values required to this argument are shown in the table below:
    
    |      key      |  value  |
    |      ---      |  -----  |
    | `'omega_RRF'` | `float` |
    | `'theta_RRF'` | `float` |
    |  `'phi_RRF'`  | `float` |
    
    where `'omega_RRF'` is the frequency of rotation of the RRF, while `'theta_RRF'` and `'phi_RRF'` are the polar and azimuthal angles of the normal to the plane of rotation in the LAB frame.
    
  **Returns**
    
  An `Observable` object representing the operator which generates the change to the RRF picture.
    

* **`Evolve(spin, dm_0, h_0, mode, T, o_change_of_picture, n_points=10)`**

  Returns the density matrix of the system after the application of the specified pulse for a time `T`, given the initial preparation of the ensemble. The evolution is performed in the picture generated by `o_change_of_picture`.
  
  **Parameters**
  
  * `spin`: `Nuclear_Spin` object representing the spin under study;
  
  * `dm_0`: `Density_Matrix` object representing the density matrix at time t=0;
  
  * `h_0`: `Operator` object representing the unperturbed Hamiltonian;
  
  * `mode`: `mode`: `pandas.DataFrame` which lists the parameters of each electromagnetic mode in the pulse. See the description of the same-named argument of the function `H_Multiple_Mode_Pulse` in page Hamiltonians for the details on the tabular organisation of these data;
  
  * `T`: `float`
  
    Duration of the pulse.
  
  * `o_change_of_picture`: `Operator` object which generates the picture where evolution is carried out;
  
  * `n_points`: `float`, counts (approximatively) the number of points per microsecond in which the time interval \[0, `T`] is sampled.
  
  **Returns**
  
  A `Density_Matrix` object representing the state of the system at time `T`.
  
  
* **`Plot_Real_Density_Matrix(dm, name='RealPartDensityMatrix', destination='Data/DensityMatrices')`**

  Generates a 3D histogram displaying the real part of the elements of the passed density matrix.
  
  **Parameters**
  
  * `dm`: `Density_Matrix`
  
    Density matrix to be plotted.
    
  * `save`: bool
  
    When `False`, the plotted graph will not be saved on disk. When `True`, it will be saved with the name passed as `name` and in the directory passed as `destination`.
    
    Default value is `False`.
    
  * `name`: string
  
    Name with which the graph will be saved.
    
    Default value is `'RealPartDensityMatrix'`.
    
  * `destination`: string
  
    Path of the directory where the graph will be saved (starting from the current directory). The name of the directory must be terminated with a slash /.
    
    Default value is the empty string (current directory).
    
  **Action**
  
  Draws a histogram on a 2-dimensional grid representing the density matrix, with the real part of each element indicated along the z axis.
  
  [[Wiki_Pictures/DensityMatrixHisto.png]]
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  