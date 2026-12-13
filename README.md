# AO* Search: Step-by-Step Simulator
 
An interactive page for learning how the AO* algorithm solves an AND-OR graph.
 
## Features
 
- Move through AO* one expansion at a time
- See node values, marked edges and solved nodes change on the graph
- Read why each node was chosen and how each cost was calculated
- Answer 10 practice questions and get a clue when an answer is wrong
- Jump from a wrong answer to the matching step in the simulation
 
## How to use
 
1. Press **Next** and **Back**, or use the left and right arrow keys.
2. Try to predict the next node before you press **Next**.
3. Answer the practice questions below the simulation.
 
## The problem
 
- Edge cost: 2
- Numbers in circles: heuristic estimates
- Double circles: primitive nodes with actual costs
- Arc between edges: AND branch
- Tie-breakers: alphabetical order for equal costs; in an AND branch, the higher cost first
 
## Note
 
"Nodes on marked paths" follows the course convention, which also counts marked edges that can no longer be reached from S.
