A set of the results obtained using Combustion Toolbox, [CEA-NASA](https://cearun.grc.nasa.gov/), [CANTERA](https://cantera.org/) & [SD-Toolbox](https://shepherd.caltech.edu/EDL/PublicResources/sdt/)<sup>1</sup>, and [TEA](https://github.com/dzesmin/TEA).

<sup>1</sup> The Shock & Detonation Toolbox uses the Cantera software package.

***

## Validation TEA 1

* Problem type: TP
* Temperature [K]   = linspace(500, 5000);
* Pressure    [bar] = logspace(-5, 2);
* Initial mixture [moles]:
  + H  = 1.0000000000e+00
  + He = 8.5113803820e-02
  + C  = 2.6915348039e-04
  + N  = 6.7608297539e-05
  + O  = 4.8977881937e-04
* List of species considered = {'C', 'CH4', 'CO2', 'CO', 'H2', 'H', 'H2O', 'He', 'N2', 'N', 'NH3', 'O'}
* URL Results TEA: https://github.com/dzesmin/TEA/blob/master/doc/examples/quick_example/results/quick_example.tea

To repeat the results, run:
```matlab
Validation_TP_TEA.m
```

<p align="left">
    <img src="https://github.com/AlbertoCuadra/combustion_toolbox/blob/master/Validations/TEA/Validation_TP_TEA/Validation_TP_TEA.svg" width="1200">
</p>

**Figure 1:** *Validation with TEA for a equilibrium composition at defined temperature and pressure. The computational time was of 5.35 seconds using a Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz for a set of 12 species considered and a total of 500 case studies.*
