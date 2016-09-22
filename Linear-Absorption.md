Quantarhei can calculate absorption spectra based on the information specified in the 'Molecule' or 'Aggregate' objects. The simplest molecule can be specified like this:

    from quantarhei import Molecule

    m = Molecule("my molecule", [0.0, 1.0])

This molecule has no absorption, because no transition dipole was specified. Nevertheless we can create an absorption spectrum object which contains it

    from quantarhei import AbsSpect, TimeAxis
    ta = TimeAxis(0.0, 2000, 5.0)
    a1 = AbsSpect(ta, m)

