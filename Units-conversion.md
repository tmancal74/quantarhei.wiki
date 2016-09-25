To convert values of physical quantities between different units, Quantarhei provides a simple conversion function. It can be used like this

    from quantarhei.units import covert

    A_eV = 1.0
    A_cm1 = convert(A_eV,from="eV",to="1/cm")

The function is aware of the default Quantarhei units and of units set by the current context manager (see [[Management of Units|Management of Units]])