Quantarhei can calculate absorption spectra based on the information specified in the ``Molecule`` or ``Aggregate`` objects. The simplest molecule can be specified like this:

    from quantarhei import Molecule

    m = Molecule("my molecule", [0.0, 1.0])

This molecule has no absorption, because no transition dipole was specified. Nevertheless we can create an absorption spectrum object which contains it

    from quantarhei import AbsSpect, TimeAxis
    ta = TimeAxis(0.0, 2000, 5.0)
    a1 = AbsSpect(ta, m)

The spectrum is calculated by ``calculate()`` method of the ``AbsSpect`` class. At this moment it would however raise an exception. We need to specify at least the transition dipole moment for one transition, in which case natural Lorenzian linewidth is calculated.

    m.set_dipole(0,1,[0.0, 1.0, 0.0])
    a1.calculate(rwa = 1.0)

The parameter ``rwa`` species the frequency which is subtracted from the transition frequencies of the molecule to make Fourier transform easier. It is advisable to submit something similar to the average frequency of the transitions.
