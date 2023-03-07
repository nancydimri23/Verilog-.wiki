**Welcome to the Verilog- wiki**  


# **Behavioural modelling**  
* Describing the module in the abstraction of the functional operation.  
* Does not implement module or design using gates.
* Implementation is done by using the initial and always blocks.  
**Initial and always block**  
* Use only register type date type in these blocks.  
* Initial block executes at zero time and then is suspended forever.  
**Example**= https://github.com/nancydimri23/Verilog-/tree/main/initial_block
* Always block execute at zero time and execute forever.  
* The input and output must be of reg type in always blocks .  
https://github.com/nancydimri23/Verilog-/tree/main/always_block  
Conclusion- Either in design or tb the input and output have to be of reg type, otherwise it will through a compilation error(illegal net type).  
 
 

