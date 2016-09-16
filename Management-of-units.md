Quantarhei provides to some extent an automatic handling of units of physical quantities like energy, time, frequency etc. Default units are those which are used for numerical calculations. Time is measured in femto-seconds, energy in radians per femto-second, Planck constant divided by two pi is equal to one. These units, however, might not be the ones in which you are used to think. Quantarhei provides context managers which handle units for certain objects. 

We will use Hamiltonian as an example. [[Here|Two level Molecule]] created a Hamiltonian of a two level molecule. This was done without any context manager so the default units were used. Let us create a Hamiltonian with the units of inverse centimeters which is common in spectroscopy.

    from quantarhei import Molecule
    from quantarhei import energy_units

    en = [0.0, 12500] # 12500 1/cm corresponds to an absorption
                      # at the wavelength of 800 nm (near infra red light)
    with energy_units("1/cm"):
        m = Molecule("Molecule with units",en)



