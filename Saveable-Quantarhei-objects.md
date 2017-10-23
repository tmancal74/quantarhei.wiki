Some important Quantarhei objects, such as those of class ```Molecule```, ```Aggregate```, ```AbsorptionSpectrum``` etc. can be saved into a file to be reloaded later.

All subclasses of the class ```Saveable``` (```quantarhei.saveable.Saveable```) can be saved using the following method

    from quantarhei import Molecule

    m = Molecule(elenergies=[0.0, 1.0])
    m.save("molecule.hdf5")


The format of saving is ```HDF5```, regardless of the chosen file extension.

Reloading has to be preceded by substantiating the class without parameters, i.e.

    m2 = Molecule()
    m2.load("molecule.hdf5")


### List of Saveable classes

1. ValueAxis
2. TimeAxis
3. FrequencyAxis
4. CorrelationFunction
5. SpectralDensity
6. Molecule

