RustyGP is designed to be a general purpose system for Linear Genetic Programming experiments, with possible extensions to other forms of genetic programming in the future. 

The following design choices were made with respect to representing a programs genotype, phenotype and fitness.  
1. Genotypes: Every program in this system will have a genotype, represented by a sequence of bytes. 
2. Phenotypes: By default Programs do not have a phenotype, but user implemented Programs likely will. The choice not to include Phenotypes in the default Program was made to allow users greater freedom in deciding what the most appropriate representation of a Phenotype is for their application. This also gives users the choice to assign multiple phenotypes to one program. If a user implements Programs which make use of Phenotypes, they must also have a function (GPMap) which can map a Genotype to their phenotype, as well as a fitness function (FitFunct) which maps the Phenotype to a fitness value.  
3. Fitness: Every program will also have a fitness value (or None if it has not been evaluated). The fitness value is assigned to a program by an [evaluator](Main-Loop#4-evaluator), which makes use of a FitFunct, and possibly a GPMap to determine fitness.

# System Overview
* [Main Loop](main-loop)
* [Interfaces](interfaces)
* [Program Representation](prog-reps)


