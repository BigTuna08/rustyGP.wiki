[[https://github.com/BigTuna08/rustyGP/blob/master/img/gp-flow.png]]

Once a population has been initialized, the main loop of the system repeats through 2.-6., until the termination condition, defined in the [examiner](Main-Loop#6-examiners) is meant.  

1. [Population Initializers](Main-Loop#1-population-initializers)
2. [Parent Selectors](Main-Loop#2-parent-selectors)
3. [Offspring Creators](Main-Loop#3-offspring-creators)
4. [Evaluators](Main-Loop#4-evaluators)
5. [Survivor Selectors](Main-Loop#5-initializers)
6. [Examiners](Main-Loop#6-examiners)