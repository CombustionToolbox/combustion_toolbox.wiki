# Getting Started 
Start MATLAB and open the folder with all the files of Combustion Toolbox. To indicate the path to MATLAB run this command in the command window: 
```matlab
>> addpath(genpath(pwd))
```
First, using Combustion Toolbox, you have to initialize the tool (load databases, set default variables, ...). To do that at the prompt type:
```matlab
>> self = App()
```
If files are indicated in path (folders and subfolders) was correctly declared, you should see something like this:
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