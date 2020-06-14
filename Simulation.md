The high-level tasks of the program are carried out by the functions defined in file `Simulation.py`.

The main function is `Simulate`, which performs an all-round simulation of the NMR/NQR experiment. Inside its scope, other functions defined in the same file are called. Below is the description of each of them.


* **`Simulate(spin_par, zeem_par, quad_par, mode, temperature, pulse_time, picture='RRF', RRF_par={'omega_RRF': 0, 'theta_RRF': 0, 'phi_RRF': 0})`**

  Runs the overall simulation.
  
  **Parameters**
  
  * `spin_par`: map containing information about the nuclear spin under consideration. The keys and values required to this argument are shown in the table below.
  
    |           key          |         value        |
    |           ---          |         -----        |
    |   `'quantum number'`   | half-integer `float` |
    | `'gyromagnetic ratio'` |        `float`       |
  
  * `zeem_par`: map containing information about the magnetic field interacting with the nuclear magnetic moment. The keys and values required to this argument are shown in the table below:

    |         key         |       value      |
    |         ---         |       -----      |
    |     `'theta_z'`     |      `float`     |
    |      `'phi_z'`      |      `float`     |
    | `'field magnitude'` | positive `float` |

    where `'theta_z'` and `'phi_z'` are the polar and azimuthal angles of the magnetic field with respect to the LAB system;

  * `quad_par`: map containing information about the quadrupolar interaction to which the nucleus is subject. The keys and values required to this argument are shown in the table below:
  
    |           key           |       value        |
    |           ---           |       -----        |
    |  `'coupling constant'`  |      `float`       |
    | `'asymmetry parameter'` | `float` in \[0, 1] |
    |       `'alpha_q'`       |      `float`       |
    |       `'beta_q'`        |      `float`       |
    |       `'gamma_q'`       |      `float`       |
    
    where `'coupling constant'` stands for the product e<sup>2</sup>qQ in the expression of the quadrupole term of the Hamiltonian, while `'alpha_q'`, `'beta_q'` and `'gamma_q'` are the Euler angles for the conversion from the system of the principal axes of the EFG tensor (PAS) to the LAB system.

  * `mode`: `pandas.DataFrame` which lists the parameters of each electromagnetic mode in the pulse. See the description of the same-named argument of the function `H_Multiple_Mode_Pulse` in page Hamiltonians for the details on the tabular organisation of these data;
  
  * `temperature`: `float`, indicating the temperature of the system (in kelvin);
  
  * `pulse_time`: `float`, indicating the duration of the pulse of radiation sent onto the sample (in microseconds).
  
  * `picture`: `string`
  
    Sets the dynamical picture where the density matrix of the system is evolved. May take the values:
    * `'IP'`, which sets the interaction picture;
    * `'RRF'` (or anything else), which sets the picture corresponding to a rotating reference frame whose features are specified in argument `RRF_par`.
    
    The default value is `RRF`.
    
  * `RRF_par`: map
  
    Specifies the properties of the rotating reference frame where evolution is carried out when `picture='RRF'`. The details on the labeling of these data can be found in the description of function `RRF_Operator`.
    
  **Action**
  
  Builds the objects associated with the nuclear spin under study and its unperturbed Hamiltonian (made up of the quadrupole and Zeeman contributions in the general case).
  
  Computes and plots the spectrum of the transitions induced by the application of the specified pulse (see the description of `Transition_Spectrum` and `Plot_Transition_Spectrum`).
  
  Computes and plots the density matrix of the system at equilibrium and then evolves it under the action of the specified pulse (see `Evolve` and `Plot_Real_Density_Matrix`). Eventually, it generates a 3D histogram showing the real part of the elements of the evolved density matrix.
  
  **Returns**
  
  1. The list of the frequencies of the transitions between the eigenstates of `h_unperturbed`;
  1. The list of the probabilities of these transitions, in the same order;
  3. The `Density_Matrix` object representing the density matrix evolved through a time `pulse_time` under the action of the specified pulse.
 

* **`Transition_Spectrum(spin, h_unperturbed, mode, T)`**

  Computes the spectrum of the transitions induced by the pulse of radiation specified by `mode` applied through a time `T`.
  
  **Parameters**
  
  * `spin`: `Nuclear_Spin` object representing the spin under study;
  
  * `h_unperturbed`: `Operator` object representing the unperturbed Hamiltonian of the system;
  
  * `mode`: `pandas.DataFrame` which lists the parameters of each electromagnetic mode in the pulse. See the description of the same-named argument of the function `H_Multiple_Mode_Pulse` in page Hamiltonians for the details on the tabular organisation of these data;
  
  * `T`: `float`, indicating the duration of the pulse.
  
  **Action**
  
  Diagonalises `h_unperturbed` and computes the frequencies of transitions between its eigenstates.
  
  Then, it determines the relative proportions of the probabilities of different transitions evaluating the quantity
  
  [[Wiki_Pictures/FermiGoldenRule.png]]
  
  for each pair of energy eigenstates.
  
  **Returns**
  
  1. The list of the frequencies of the transitions between the eigenstates of `h_unperturbed`.
  
  1. The list of the probabilities of the transitions between the eigenstates of `h_unperturbed`.
  
  The frequencies and probabilities located in the same position in the list refer to the same transition.
  
  
* **`Plot_Transition_Spectrum(frequencies, probabilities)`**

  Plots the transition probabilities as a function of the corresponding frequencies.
  
  **Parameters**
  
  * `frequencies`: list
  
    Frequencies of the transitions.
    
  * `probabilities`: list
  
    Probabilities of the transitions.
    
  **Action**
  
  Generates a graph with the frequencies of transition on the x axis (in MHz) and the probabilities on the y axis (in arbitrary units).
  
  [[Wiki_Pictures/TransitionSpectrum.png]]


* **`RRF_Operator(spin, RRF_par)`**

  Returns the operator for the change of picture equivalent to moving to the RRF.
  
  **Parameters**
  
  * `spin`: `Nuclear_Spin`
  
    Spin under study;
  
  * `RRF_par`: map
  
    Specifies the properties of the rotating reference frame. The keys and values required to this argument are shown in the table below:
    
    |      key      |  value  |
    |      ---      |  -----  |
    | `'omega_RRF'` | `float` |
    | `'theta_RRF'` | `float` |
    |  `'phi_RRF'`  | `float` |
    
    where `'omega_RRF'` is the frequency of rotation of the RRF, while `'theta_RRF'` and `'phi_RRF'` are the polar and azimuthal angles of the normal to the plane of rotation.
    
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
  
  * `n_points`: `int`, counts (approximatively) the number of points per microsecond in which the time interval \[0, `T`] is sampled.
  
  **Returns**
  
  A `Density_Matrix` object representing the state of the system at time `T`.
  
  
* **`Plot_Real_Density_Matrix(dm)`**

  Generates a 3D histogram displaying the real part of the elements of the passed density matrix.
  
  **Parameters**
  
  * `dm`: `Density_Matrix`
  
    Density matrix to be plotted.
    
  **Action**
  
  Draws a histogram on a 2-dimensional grid representing the density matrix, with the real part of each element indicated along the z axis.
  
  [[Wiki_Pictures/DensityMatrixHisto.png]]
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  