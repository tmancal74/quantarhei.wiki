### Usage

Units of energy are controlled by the *energy_units* context manager. The usage is like this

    from quantarhei import energy_units

    with energy_units("1/cm"):
        do_something_with_energy_quantities()

### Supported units

The following units are supported:

| Units  | Description| Conversion factor |
|:------:|:-----------|------------------:|
| rad/fs | radians per femtosecond | 1.0  |
| int    | internal units       | now 1.0 |
| eV     | electron Volts          | ...  |
| THz    | tera Herz               | ...  |

'J' ... Joules

'SI' ... Joules
