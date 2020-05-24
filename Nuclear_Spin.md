`Nuclear_Spin` is the package dedicated to the definition of the same-named class, whose instances represent full-fledged nuclear spins, equipped with their Operator representations in cartesian and spherical components and other useful parameters.

### Class Nuclear_Spin

Atomic nuclei, which are the main physical systems investigated through NMR/NQR techniques, possess a spin or intrinsic angular momentum. With respect to the orbital angular momentum, spin quantum numbers can take half-integer values

s = 1/2  1  3/2  2  5/2  ...

so that the multiplicity of their states can take both even and odd values.

The spin vector operator **I** can be expressed in different basis. Its cartesian components are denoted as I<sub>x</sub>, I<sub>y</sub>, I<sub>z</sub>, and obey the commutation relation

\[I<sub>i</sub>, I<sub>j</sub>] = i hbar \epsilon<sub>ijk</sub> I<sub>k</sub>

The spherical components of **I** are indicated as I<sub>0</sub>, I<sub>+1</sub> and I<sub>-1</sub>, and they are related to the cartesian basis through the following conversion rules

I<sub>+1</sub> = I<sub>x</sub> + i I<sub>y</sub>

I<sub>-1</sub> = I<sub>x</sub> - i I<sub>y</sub>

I<sub>0</sub> = I<sub>z</sub>