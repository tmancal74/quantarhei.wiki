####In version 0.1

All Quantarhei objects which subclass the class ```Plotable``` can be plotted by ```matplotlib``` library and the figures can be saved. See [[Plotable class|Plotable class]] documentation for more details.


### List of Plotable classes

``quantarhei.DFunction``
* If x-axis has units management (TimeAxis, FrequencyAxis), label is created automatically

``quantarhei.CorrelationFunction``
* x-axis controlled by ``time_units`` context manager, y-axis by ``energy_units`` context manager

``quantarhei.SpectralDensity``
* both axes are controlled by ``energy_units`` context manager; one may specify y-axis units independently

``quantarhei.AbsSpectrum``
* x-axis controlled by ``energy_units`` context manager; y-axis in default units

``quantarhei.AbsSpectrumContainer``
* collection of ```AbsSpectrum``` objects to be plotted in one plot





