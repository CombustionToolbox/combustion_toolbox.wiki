# Getting Started 
```matlab
% INITIALIZE
self = App('Soot formation');
```
# Setting the state
```matlab
% INITIAL CONDITIONS
self = set_prop(self, 'TR', 300, 'pR', 1 * 1.01325, 'phi', 0.5:0.01:5);
self.PD.S_Fuel     = {'CH4'};
self.PD.S_Oxidizer = {'O2'};
self.PD.S_Inert    = {'N2', 'Ar', 'CO2'};
self.PD.proportion_inerts_O2 = [78.084, 0.9365, 0.0319] ./ 20.9476;
% ADDITIONAL INPUTS (DEPENDS OF THE PROBLEM SELECTED)
self = set_prop(self, 'pP', self.PD.pR.value, 'TP', 3000); 
```
# Chemical Equilibrium
```matlab
self = SolveProblem(self, 'TP');
```
# Shocks and Detonations

# Thermodynamic Properties

# Congratulations!
Congratulations you have finished the Cantera Matlab tutorial! You should now be ready to begin using Cantera on your own.