### Default units

**rad/fs**

### Relation to other quantities

In Quantarhei, frequency plays essentially the same role as energy. We use frequency for quantities related to optics, e.g. for frequency of light. Frequency dependent quantities such as spectra are alternatively often represented by the light wavelength. In Quantarhei, frequencies can be directly converted to wavelength, but energies not. THIS FEATURE IS EXPERIMENTAL, and if not proven useful, it will be changed.

### Usage

Units of energy are controlled by the *frequency_units* context manager. The usage is like this

    from quantarhei import frequency_units

    with frequency_units("1/cm"):
        do_something_with_frequency_quantities()

### Supported units

The units in a table below are supported. Conversion factor is expressed using values from the *scipy.constants* package imported in the following way

    import scipy.constants as const


| Units  | Description| Conversion factor |
|:------:|:-----------|------------------:|
|  int   | internal units          | 1.0  |
| rad/fs | radians per femtosecond | 1.0  |
| 1/cm   | inverse centimeters     | const.pi* const.c*2.0e-13 |
| THz    | tera Herz               | const.pi*2.0e-03 |
| Hz     | Hz                      | ... |
| SI     | Hz                      | ... |

Internal units are rad/fs, but in future, the user will have a choice of different internal units. 

### Special conversions

The frequencies can be converted to nano meters *nm*. This can be useful e.g. for plotting absorption spectra.

    import quantarhei as qr
    
    ta = qr.TimeAxis(0.0, 1000, 0.5)

    with qr.energy_units("1/cm"):
        m = qr.Molecule("Molecule",[0.0,10000.0])

    m.set_dipole(0,1,[0.0, 1.0, 0.0])
    abs = qr.AbsSpect(ta,m)

    with qr.frequency_units("nm"):
       abs.plot()

This will result in an absorption spectrum plot against the wavelength axis.
    