### Usage

Units of energy are controlled by the *energy_units* context manager. The usage is like this

    from quantarhei import energy_units

    with energy_units("1/cm"):
        do_something_with_energy_quantities()

### Supported units

The following units are supported:

'rad/fs' ... radians per femtosecond

'int' ... internal units (usually rad/fs, but could be set into something else)

'eV' ... electron Volts

'THz' ... Tera Herz

'J' ... Joules

'SI' ... Joules
