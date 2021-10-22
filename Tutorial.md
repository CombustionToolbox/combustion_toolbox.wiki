# Getting Started 
Start MATLAB and set the folder where you have downloaded Combustion Toolbox. To include files in PATH run this command in the command window: 
```matlab
>> addpath(genpath(pwd))
```
First, using Combustion Toolbox, you have to initialize the tool (load databases, set default variables, ...). To do that at the prompt type:
```matlab
>> self = App()
```
If files contained in Combustion Toolbox are correctly declared, you should see something like this:
```matlab
self = 

  struct with fields:

            E: [1×1 struct]
            S: [1×1 struct]
            C: [1×1 struct]
         Misc: [1×1 struct]
           PD: [1×1 struct]
           PS: [1×1 struct]
           TN: [1×1 struct]
    DB_master: [1×1 struct]
           DB: [1×1 struct]
```
# Setting the state
Indicate temperature and pressure of the initial mixture
 ```matlab
>> self = set_prop(self, 'TR', 300, 'pR', 1 * 1.01325);
```
Indicate species and nº moles of each species in the initial mixture (e.g., stochiometric CH4-ideal_air mixture)
```matlab
>> self.PD.S_Fuel     = {'CH4'};
>> self.PD.N_Fuel     = 1;
>> self.PD.S_Oxidizer = {'O2'};
>> self.PD.N_Oxidizer = 2;
>> self.PD.S_Inert    = {'N2'};
>> self.PD.N_Inert    = 7.52;
```

# Chemical Equilibrium
Depending of the problem that you want to solve, you may need to set additional inputs. For example, to compute the equilibrium composition at a defined temperature and pressure (TP) we have to set these values as
```matlab
>> self = set_prop(self, 'pP', self.PD.pR.value, 'TP', 3000);
```
and to solve the problem aforementioned
```matlab
>> self = SolveProblem(self, 'TP');
```
By default, this routine print the results through the command window (set self.Misc.FLAG_RESULTS to false if you do not want it) which gives


# Shocks and Detonations

# Thermodynamic Properties

# Congratulations!
Congratulations you have finished the Cantera Matlab tutorial! You should now be ready to begin using Cantera on your own.