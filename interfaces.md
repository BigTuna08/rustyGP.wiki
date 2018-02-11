### Program
`geno_ref() -> &Vec<u8>  `  
`mut_geno_ref() -> &mut Vec<u8>`
`get_fitness() -> f32`  
`set_fitness(fitness: f32) -> () `  

### Population
`members_ref() -> &Vec<Program>  //select parents`  
`mut_members_ref() -> &mut Vec<Program>  //keep survivors`  

### Population Initializer
`new_pop() -> Population`  

### Parent Selector
`select_parents(pop: &Population) -> Vec<&Program>`  

### Offspring Creator
`create_offspring(parents: Vec<&Program>, number: u32) -> Vec<Program>`  
 
### Evaluator
`evaluate_progs(&mut Vec<Programs>) -> ()  //sets fitness for Programs`  

### Survivor Selector  
`create_next_gen(pop: Population, new_members: Vec<Program>) -> Population`  

### Examiner
`examine(pop: &Population) -> ()  // checks for termination, and can record data`  
`is_terminated() -> bool  `  


