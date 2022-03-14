<p align="left">
    <img alt="UC3M" style="border-width:0" src="https://github.com/AlbertoCuadra/combustion_toolbox/blob/master/GUI/Icons/logo.svg" width="1500"/></a>
</p>

***


Welcome to the Combustion Toolbox wiki!

Here you will hopefully find all the information you need to understand how to start using Combustion Toolbox and how is running in the background. Even though we are **writing the documentation**, feel free to raise an issue by requesting additional documentation if you want more details on how something works or on a feature and we will try to prioritize it.

## Features

* The code computes the equilibrium composition by minimization of the Gibbs–Helmholtz free energy by using Lagrange multipliers and allows `gaseous and condensed species`.
* The code also computes equilibrium properties of `ideal plasmas`, i.e., no coulombic interactions are considered.
* It employs `NASA’s 9-coefficient polynomial` fits to evaluate the thermodynamic properties.
* `Chemical equilibrium problems:`
  - TP: Equilibrium composition at defined temperature and pressure
  - HP: Adiabatic temperature and composition at constant pressure
  - SP: Isentropic compression/expansion to a specified pressure
  - TV: Equilibrium composition at defined temperature and constant volume
  - EV: Adiabatic temperature and composition at constant volume
  - SV: Isentropic compression/expansion to a specified volume
* `Shock calculations:`
  - Pre-shock and post shock states
  - Equilibrium or frozen composition
  - Incident or reflected shocks
  - Chapman-Jouguet detonations and overdriven detonations
  - Hugoniot curves
  - Ideal jump conditions for a given adiabatic index and pre-shock Mach number
* `Propellant rocket performance assuming:`
  - Infinite-Area-Chamber model (IAC)
  - Finite-Area-Chamber model (FAC) - under development -
* All the routines and computations are encapsulated in a more comprehensive and `user-friendly GUI`.
* The code `is in it’s transition to Python`.
* Export results in a spreadsheet
* Export results as a .mat format
* `Display predefined plots` (e.g., molar fraction vs equilence ratio)