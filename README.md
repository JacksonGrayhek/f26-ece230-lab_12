# Number Theory: Addition

In this lab, you’ve learned about One Hot and Binary state machines and how to build them.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Name
Jackson Grayhek and Rowen Lair
## Summary
In this lab, we learned how to design state machines in Verilog using a One Hot implementation and a Binary implementation. 
## Lab Questions

### Compare and contrast One Hot and Binary encodings

One Hot encodings use one flip-flop for every state whereas Binary encodings assign binary bit patterns for each state which requires only lgN (log base 2) flip-flops. 

### Which method did your team find easier, and why?

I found the One Hot method easier because the combinatorial logic was simpler to figure out for the state machine. The Binary design used more complicated logic. 

### In what conditions would you have to use one over the other? Think about resource utilization on the FPGA.

You would have to use the Binary design over the One Hot design of the same state machine if the state machine has a high number of states. 
