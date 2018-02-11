[[https://github.com/BigTuna08/rustyGP/blob/master/img/gp-flow.png]]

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

  