# Getting Started 
```matlab
>> self = App('Soot formation');
```
# Setting the state
```matlab
>> self = set_prop(self, 'TR', 300, 'pR', 1 * 1.01325, 'phi', 1);
>> self.PD.S_Fuel     = {'CH4'};
>> self.PD.S_Oxidizer = {'O2'};
>> self.PD.S_Inert    = {'N2'};
>> self.PD.proportion_inerts_O2 = 79/21;
>> self = set_prop(self, 'pP', self.PD.pR.value, 'TP', 3000); 
```
# Chemical Equilibrium
```matlab
>> self = SolveProblem(self, 'TP');
```
# Shocks and Detonations

# Thermodynamic Properties

# Congratulations!
Congratulations you have finished the Cantera Matlab tutorial! You should now be ready to begin using Cantera on your own.