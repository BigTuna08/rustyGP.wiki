[[https://github.com/BigTuna08/rustyGP/blob/master/DOC/img/gp-flow.png]]

Once a population has been initialized, the main loop of the system repeats through 2.-6., until the termination condition, defined in the [examiner](Main-Loop#6-examiners) is meant.  

1. [Population Initializers](Main-Loop#1-population-initializers)  
2. [Parent Selectors](Main-Loop#2-parent-selectors)
3. [Offspring Creators](Main-Loop#3-offspring-creators)
4. [Evaluators](Main-Loop#4-evaluators)
5. [Survivor Selectors](Main-Loop#5-initializers)
6. [Examiners](Main-Loop#6-examiners)

### 1. Population Initializers  
Used to create the initial Population of programs, through the new_pop() method.  
The Population must contain a Vector of Programs, known as its members.  
The Programs must contain a Vector of bytes (u8 in rust), known as its genotype.   

A default implementation of Population Initializer is the SimplePopInit struct, which takes 2 parameters, pop_size, and prog_length, an returns a Population of pop_size Programs, each prog_length bytes long.  

When implementing this interface, you must consider how to construct the population, as well as individual programs. Consider what your implementation of Population and Program each will look like.  


### 2. Parent Selectors  
Parent selectors are used for selecting members of the population to be used for creating offspring.  They take a reference to the Population, and returns a Vector of references to Programs in the Population which will serve as parents.  

By default Programs have a floating point value which represents its fitness, and can be used when selecting parents. (Idea) Less general selectors can be implemented by user to take advantage of other information from Program implementation.  


### 3. Offspring Creators
Offspring creators create new programs through the mutation and/or recombination. Given a Vector of references to parent Programs, Offspring creators return a Vector of new Programs. Offspring creators will contain Mutators & Recombiners, and the logic for applying them. 

An aim for this project is to have a library of Mutators & Recombiners which can be used along with user defined ones to build Offspring Creators. 

### 4. Evaluators
Evaluators have the responsibility of interpreting the Programs, and assigning fitness values (and often phenotypes) to the Programs, using FitFuncts and GPMaps.

In the simplest Programs in this system, such as SimpleProg, do not have phenotypes, only fitness values. In this case the Evaluator simply evaluates the genotype of the program, and assigns it a fitness value.

In the case of Programs with phenotypes, such as SimpleProgPheno, evaluators first evaluate and assign the Programs phenotype using a GPMap, and then assign a fitness values based on the phenotype using a FitFunct. It is also possible for a Program implementation to have multiple phenotypes. In this case user must implement GPMap(s) to map genotype to phenotypes, and a FitFunct which makes use of the multiple phenotypes.

### 5. Survivor Selectors
Survivor selectors are used to decide which programs will be in the Population in the next generation. They consume the current Population, and list of offspring, and return a new Population. The new Population may only contain programs from the offspring, or may also include programs from previous generations, depending on the user implementation.  

### 6. Examiners
Examiners look at new Population once created, and have two roles in the system. The first is to record information (such as the best, worst and average fitness values), and the second is to determine termination of the algorithm. 

Termination conditions could be based on # of generations, best fitness, fitness change rate, for example.