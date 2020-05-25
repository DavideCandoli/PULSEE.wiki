`Nuclear_Spin` is the package dedicated to the definition of the same-named class. Its instances represent full-fledged nuclear spins, equipped with their Operator representations in cartesian and spherical components and other useful parameters.

### Class Nuclear_Spin

Atomic nuclei, which are the main physical systems investigated through NMR/NQR techniques, possess a spin or intrinsic angular momentum. As opposed to the orbital angular momentum, spin quantum numbers can take half-integer values

s = 1/2 1 2 5/2  ...

so that the multiplicity of their states can take both even and odd values.

The spin vector operator **I** can be expressed in different bases. Its cartesian components are denoted as I<sub>x</sub>, I<sub>y</sub>, I<sub>z</sub>, and obey the commutation relation

![equation](<img src="http://www.sciweavers.org/tex2img.php?eq=%5BI_x%2C%20I_y%5D%20%3D%20i%20%5Chbar%20%20%5Cepsilon_%7Bijk%7D%20I_z&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="[I_x, I_y] = i \hbar  \epsilon_{ijk} I_z" width="253" height="21" />)

The spherical components of **I** are indicated as I<sub>0</sub>, I<sub>+1</sub> and I<sub>-1</sub>, and they are related to the cartesian basis through the following conversion rules

I<sub>+1</sub> = I<sub>x</sub> + i I<sub>y</sub>

I<sub>-1</sub> = I<sub>x</sub> - i I<sub>y</sub>

I<sub>0</sub> = I<sub>z</sub>