Chemical equilibrium routines


***
### complete_combustion(self, mix, phi)
For a given initial mixture computes the number of moles considering a complete combustion process (without dissociation).

* **Input**: (self, mix, phi)
  * **self** - global struct with all the data of the program.
  * **mix** - instance of struct mixture.
  * **phi** - equivalence ratio of the mixture
* **Output**: [N0, species]
  * **N0** - vector with the number of moles of the species considered in the complete combustion process.
  * **species** - species considered in the complete combustion process. At the moment, species = {'CO2', 'CO', 'H2O', 'H2', 'O2'}.
***
### equilibrate(self, mix1, pP)
For a given initial mixture and problem type ('TP', 'HP', 'SP', 'TV', 'EV' or 'SV') computes the final state.

* **Input**: (self, mix1, pP)
  * **self** - global struct with all the data of the program.
  * **mix1** - instance of struct mixture for the initial state.
  * **pP** - equivalence ratio of the mixture
* **Output**: [N0, species]
  * **mix2** - instance of struct mixture for the final state of the specified chemical transformation.