The graphic user interface (GUI) provides a direct and user-friendly access to the software and its features. If the user needs to implement sophisticated pulse sequences with several pulses in succession, or requires the raw data from the program's output, then the use of a script is recommended; conversely, if one's purpose is to perform a fast and easy simulation, the GUI turns very helpful.

In the following, the structure of the interface is described and illustrated.

The application connected with the simulation software is called PulseBit, and is divided in three main sections:
1. **System parameters**: Lists the set of physical quantities of the nuclear system which are relevant for the scope of an NMR/NQR experiment;
1. **Pulse sequence**: Lists the set of parameters associated with each electromagnetic pulse involved in the experiment.
1. **Results of the simulation**: Provides the parameters of the experimental procedure and shows the final plots of the NMR spectrum and the evolved state at each stage of the pulse sequence.

**Remark:** In the whole application, a text input left empty will make the corresponding quantity take a null value. This is not always a safe practice, because in some circumstances it might raise an error.

### System parameters

[[Wiki_Pictures/GUISystemParameters1.png]]

The first panel of the GUI, labeled **System**, stores all the input values which determine the intrinsic properties of the nuclear system.

* **Nuclear species**

  Dropdown menu which lists a number of the most common elements investigated in NMR/NQR experiments. Selecting one of them will automatically set the spin quantum number and the gyromagnetic ratio to their known value for that element.
  
* **Spin quantum number**

  Once an acceptable input is validated, a grid of (2s+1)x(2s+1)  cells will appear on the bottom of the page, which allows the manual entry of each element of the initial density matrix.
  
  [[Wiki_Pictures/GUISystemParameters2.png]]
  
  If the value entered in this place cannot be interpreted as a spin quantum number, an error message will appear just below the text input.
  
* **Gyromagnetic ratio**

  The name of this input is self-explanatory.
  
* **Magnetic field**

  Set of parameters associated with the external magnetic field applied to the system.
  
  * Field magnitude
  * Theta<sub>z</sub>
  * Phi<sub>z</sub>
  
  The two angles stand respectively for the polar and azimuthal angle which define the orientation of the magnetic field with respect to the LAB frame.
  
* **Quadrupole interaction**

  Set of parameters associated with the quadrupole interaction of the system.
  
  * Coupling constant e<sup>2</sup>qQ
  * Asymmetry parameter
  * Alpha<sub>q</sub>
  * Beta<sub>q</sub>
  * Gamma<sub>q</sub>
  
  The three angles stand for the Euler angles which specify the relative orientation of the system of the principal axes of the EFG and the LAB system.
  
* **Relaxation time**

  Characteristic time of the relaxation process of the magnetization.
  
* **Initial density matrix**

  Controls of the shape of the density matrix before the application of any pulse.
  
  * Canonical
  
    When it is checked, the system will be prepared in its equilibrium state at the specified temperature. When it is not checked, the grid of inputs associated with the initial density matrix is enabled.
    
  * Temperature

  * Elements of the initial density matrix
  
When all the required information has been provided, the system can be initialised after pressing the button **Set up the system** which appears at the bottom of the page.

After setting up the nuclear system, a histogram representation of the real part of the initial density matrix appears just above the button.

[[Wiki_Pictures/GUISystemParameters3.png]]

If the set up of the system fails, an error message will appear at the bottom of the page which explains what has gone wrong. Also, a button named **traceback** will appear on screen: pressing this button will quit the application and print on terminal all the details associated with this error.
  
  
  
  
  
  
  
  