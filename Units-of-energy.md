### Default units

**rad/fs**

### Usage

Units of energy are controlled by the *energy_units* context manager. The usage is like this

    from quantarhei import energy_units

    with energy_units("1/cm"):
        do_something_with_energy_quantities()

### Supported units

The following units are supported:

| Units  | Description| Conversion factor |
|:------:|:-----------|------------------:|
|  int   | internal units          | 1.0  |
| rad/fs | radians per femtosecond | 1.0  |
| eV     | electron Volts          | ...  |
| THz    | tera Herz               | ...  |
| J      | Joules                  | ...  |
| SI     | Joules                  | ...  |

Internal units are rad/fs, but in future, the user will have a choice of different internal units. 

Usage of SI units 'J' or 'SI' is not recommended. They are here for the sake of completeness, but the numbers corresponding to atomic quantities expressed on SI units are extremely small and not suitable for numerics at all.