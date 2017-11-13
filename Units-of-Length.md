(See also: [[Management of units|Management of Units]], [[Units conversion|Units conversion]] and [[Manager class|Manager class]])

### Default units

``A`` (Angstrom)

### Usage

Units of energy are controlled by the *length_units* context manager. The usage is like this

    from quantarhei import length_units

    with length_units("nm"):
        do_something_with_length_quantities()

### Supported units

The units in a table below are supported. Conversion factor is expressed using values from the *scipy.constants* package imported in the following way

    import scipy.constants as const


| Units  | Description| Conversion factor |
|:------:|:-----------|------------------:|
|  int   | internal units          | 1.0  |
| A      | Angstroms               | 1.0  |
| nm     | nano meters             | 10.0 |
| m      | meters                  | 1.0e10 |
| SI     | Joules                  | 1.0e10 |

Internal units are A, but in future, the user will have a choice of different internal units. 

Usage of SI units 'J' or 'SI' is not recommended. They are here for the sake of completeness, but the numbers corresponding to atomic quantities expressed on SI units are extremely small and not suitable for numerics at all.