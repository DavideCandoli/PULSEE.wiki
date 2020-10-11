The graphic user interface (GUI) provides a direct and user-friendly access to the software and its features. If the user needs to implement sophisticated pulse sequences with several pulses in succession, or requires the raw data from the program's output, then the use of a script is recommended; conversely, if one's purpose is to perform a fast and easy simulation, the GUI turns very helpful.

In the following, the structure of the interface is described and illustrated.

The application connected with the simulation software is called PulseBit, and is divided in four main sections:
1. **System parameters**: Lists the set of physical quantities of the nuclear system which are relevant for the scope of an NMR/NQR experiment;
1. **Pulse sequence**: Lists the set of parameters associated with each electromagnetic pulse involved in the experiment;
1. **Evolved states**: Displays the density matrix of the system at each stage of the pulse sequence;
1. **NMR/NQR Spectrum**: Lists the set of parameters associated with the acquisition and analysis of the FID signal and shows the graph of the resulting NMR spectrum.

**Remark:** In the whole application, a text input left empty will make the corresponding quantity take a null value. This is not always a safe practice, because in some circumstances it might raise an error.


### System parameters

[[Wiki_Pictures/GUISystemParameters1.png]]

The first panel of the GUI, labeled **System**, stores all the input values which determine the intrinsic properties of the nuclear system.

* **Retrieve configuration**

  In order to perform a simulation with the same input parameters already employed in a previous run of the GUI, one can specify the name of the JSON file where those input have been stored and press this button to fill in all the inputs just as they were set in the simulation which is to be reproduced.
  
  **Remark:** This button simply writes the parameters in the corresponding inputs of the GUI, but doesn't run the simulation automatically. One has to manually set up the system, the pulse sequence, launch the simulation and perform the data acquisition and analysis in order to visualize the results.
  
  Learn how to generate a JSON file which stores the inputs of a simulation below in this document, where the action of the button **Save configuration** is described.

* **General properties**
  
  At the top of the page there are the inputs for some fundamental parameters of the system.
  
  * A dropdown menu provides a list of chemical elements which is read directly from a JSON file named *nuclear_species.txt*. This file must contain information about the spin quantum number and gyromagnetic ratio of each nucleus in the list, formatted as follows
  
    ```
    {"species_1": {"spin quantum number": s_1, "gamma/2pi": g_1},
     "species_2": {"spin quantum number": s_2, "gamma/2pi": g_2},
     [...]
     }
    ```
  
    Selecting one of the elements in the dropdown will automatically set the spin quantum number and the gyromagnetic ratio to their known value for that element.
  
  * Spin quantum number
  
  * Gamma/2pi
  
    Reduced gyromagnetic ratio of the nuclear spin.
  
* **Magnetic field**

  Set of parameters associated with the external magnetic field applied to the system.
  
  * Field magnitude
  * Theta<sub>z</sub>
  * Phi<sub>z</sub>
  
  The two angles stand respectively for the polar and azimuthal angles which define the orientation of the magnetic field with respect to the laboratory frame.
  
* **Quadrupole interaction**

  Set of parameters associated with the quadrupole interaction of the system.
  
  * Coupling constant e<sup>2</sup>qQ
  * Asymmetry parameter
  * Alpha<sub>Q</sub>
  * Beta<sub>Q</sub>
  * Gamma<sub>Q</sub>
  
  The three angles stand for the Euler angles which specify the relative orientation of the system of the principal axes of the EFG and the laboratory system.
  
  Once the system has been set up, an additional label appears that shows the value of the quantity nu<sub>Q</sub>.
  
* **Decoherence time**

  Characteristic time of the exponential decay of the magnetization.
  
  [[Wiki_Pictures/GUISystemParameters2.png]]
  
* **Initial density matrix**

  Controls of the state of the system before the application of any pulse. The state can be assigned in two alternative ways:
  1. When the checkbox **Canonical** is active, the system will be prepared in its equilibrium state at the temperature specified in the same-named input;
  
  1. If the user wants to set an arbitrary matrix, he has to generate the grid of inputs associated with the initial density matrix' elements by pressing the button **Set density matrix element by element**. Then, a grid of (2s+1)x(2s+1) cells, where s is the specified spin quantum number, will appear at the bottom of the page, which allows the manual entry of each element of the initial density matrix. These inputs are enabled only when the checkbox Canonical is not active.
  
When all the required information has been provided, the system can be initialised after pressing the button **Set up the system** which appears at the bottom of the page.

After setting up the nuclear system, a histogram representation of the real part of the initial density matrix appears just above the button.

If the set up of the system fails, an error message will appear at the bottom of the page which explains what has gone wrong. Also, a button named **traceback** will show up: pressing this button will quit the application and print on terminal all the details of the error occurred.
  

### Pulse sequence

[[Wiki_Pictures/GUIPulseSequence1.png]]

The second panel of the GUI, labeled **Pulse**, is dedicated to the parameters of the electromagnetic pulses involved in the experiment.

* **Number of pulses**

  Sets the number of pulses which make up the sequence. This number is limited to a maximum of 4 by the GUI, while it has no upper bound in a generic simulation code.
  
  When this input is confirmed pressing return, the parameters associated to these pulses appear on the left.
  
  If a non-valid input is entered, an error message will appear explaining the problem.
  
* **Pulse #n**

  For each pulse in the sequence, the set of parameters will include the following controls:
  
  * Time
   
    Time duration of the pulse.
    
  * Table of the electromagnetic modes
  
    The pulse might be formed by 1 or 2 linearly polarized modes of radiation. In order to set this number, the **+** and **-** buttons have been implemented.
    
    The table lists all the fundamental parameters of each mode, namely:
      * Frequency
      * Amplitude
      * Phase
      * Theta
      * Phi
    
    where the last two are respectively the polar and azimuthal angles specifying the direction of linear polarization of the mode.
    
  * RRF/IP
  
    These buttons represent two alternative ways to carry out the evolution of the system, as explained by pressing the question mark on their right.
    
    When RRF (Rotating Reference Frame) is down, the state of the system is evolved in a frame rotating with respect to the laboratory frame with the angular frequency and the direction of rotation to be specified in the text inputs below (theta<sub>RRF</sub> and phi<sub>RRF</sub> indicate the direction of the *angular frequency vector*). This method is recommended when the applied pulse has a well-defined circular polarization, so that casting the state of the system in a frame which rotates together with the applied rotating field eliminates any time-dependence in the Hamiltonian of the system, leading to exact results of integration.
    
    When IP (Interaction Picture) is down, the state of the system is evolved in a dynamical picture where the only relevant term of the Hamiltonian is the perturbing field.

When all the desired pulses have been defined exhaustively, the pulse sequence must be set up by pressing the button at the bottom of the page, named **Set up the pulse sequence**.

If anything fails in this task, an error message will be displayed at the bottom of the page, together with a **traceback** button with the same function as in the previous panel.


### Evolved states

[[Wiki_Pictures/GUIEvolvedStates1.png]]

The third panel of the GUI (labeled **Evolve**) is where the evolution of the system is triggered and the evolved states of the system are visualized.

The evolution is started after pressing the blue button **Launch evolution**. The failure of this task is followed by an error message and a traceback button, just like for the other buttons.

This step of the computation may require some time to complete - from few seconds to minutes - the duration being determined essentially by the time length of the pulses set in the previous panel. During this time, the application won't respond to the user.

Once this computation is over, the density matrices corresponding to the states of the system after each step of the pulse sequence are displayed in the form of histograms indicating the real part of the density matrix.

[[Wiki_Pictures/GUIEvolvedStates2.png]]


### NMR/NQR Spectrum

[[Wiki_Pictures/GUINMRSpectrum1.png]]

The fourth panel of the GUI (labeled **Spectrum**) contains a set of inputs which allow the user to manipulate the signal and plot its Fourier spectrum.

* **Save configuration**

  Stores all the values of the inputs written in each panel of the GUI in a JSON file whose name is to be specified in the blank below the button. This allows the exact reproduction of the current simulation in the future.
  
  See the description of button **Retrieve configuration** above to learn how to reset the data stored in such a file.

* **Acquisition of the FID**

  Set of parameters connected with the generation of the free induction decay (FID) signal.
  
  * Normal to the plane of the detection coil
  
    These angles determine the direction of the orthogonal coils employed for the measurement of the FID signal.

    Be aware that they represent the polar and azimuthal angles of the **normal** to the plane of the detection coils, so that theta=0, phi=0 actually correspond to the conventional configuration where the two coils are oriented along the x and y axes of the laboratory system.
    
  * Time of acquisition of the FID signal
  
    Duration of the time interval of acquisition, starting just after the shut-off of the last pulse.
    
  * #points/us
  
    Number of points per microsecond which sample the time interval of acquisition.
    
    This parameter is crucial, since it ultimately determines the correct simulation of the FID signal. Indeed, according to Nyquist sampling theorem, in order to conserve the original shape of a continuous signal its sampling must be performed at a frequency which is at least twice the maximum frequency of its spectrum.
    
  Once these values have been written, the FID is generated by pressing the button **Acquire FID signal** (any error occurring at this point is handled with the traditional message-traceback button strategy).
  
  This step of the computation may require some time to complete - from few seconds to minutes - the duration being determined essentially by the specified time of acquisition. During this time, the application won't respond to the user.
  
* **Fourier analysis**
  
  Set of parameters connected with the generation of the Fourier transform of the FID signal (NMR/NQR spectrum).

  * Separate plots for counter-rotating Fourier components
  
    This checkbox determines if the Fourier transform is to be computed and plotted only in the frequency domain specified later or also in its negative counterpart (i.e. if only a single sense of rotation is to be considered or both).
    
    When it is not checked, the resulting NMR spectrum will be plotted in a single graph. When it is checked, the NMR spectra for counter-rotating Fourier components will be plotted in two separate graphs.
    
  * Square modulus of the NMR/NQR spectrum
  
    When it is checked, a graph of the square modulus of the complex Fourier spectrum is shown rather than its separate real and imaginary parts.
    
  * Frequency domain of the NMR/NQR spectrum
  
    Left and right bounds of the frequency domain where the NMR/NQR spectrum is to be plotted.
    
  The Fourier transform is computed pressing the button **Perform Fourier analysis**, which also prints on screen a graph of the NMR/NQR spectrum. Any error is handled through the traditional message-traceback button strategy.
  
  The time of acquisition of the FID determines the duration of this task, which may be stretched further by asking to compute the Fourier transform in both the positive and negative ranges. Again, the program won't respond to the user until the computation is over.
    
* **Phase adjustment**

  Set of parameters connected with the adjustment of the relative phase between the real and imaginary parts of the NMR/NQR spectrum in order to observe the dispersive/absorptive lorentzian shapes.
  
  * Peak frequency
  
    Position of the peak with respect to which the phase adjustment is to be performed.
    
  * Width of the domain of integration
  
    Sets the length of the interval (centered at the specified peak frequency) where the integration of the Fourier spectrum is carried out for the calculation of the corrective phase. This interval must include the full peak under study and none of the others in order for the phase adjustment to succeed.
    
  Once these inputs have been given, the button **Adjust phase** triggers the calculation of the phase shift required for the correction of the spectrum and a recalculation of this latter, which is eventually plotted on screen. Any error is handled through the traditional message-traceback button strategy.
  
  The considerations about the time required to compute the Fourier spectrum apply also to this task.
  
[[Wiki_Pictures/GUINMRSpectrum2.png]]


  
  
  
  
  
  