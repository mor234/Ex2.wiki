**Goal of the game**: To score as many points as possible
(By eating Pokemon) with performing as few Move actions as possible. 
 
## The algorithm:
Before starting the game put the agents in the position of the Pokemon.  
If there are more agents than Pokemon, put the remaining agents at the first point in the graph.  
During the game, computers for the first agent to which Pokemon is closest, mark the Pokemon as "caught" for this round, and place the next vertex for this agent to be the next vertex in the path leading to Pokemon by using the DWGraphAlgo shortestPath function.  
Go to the next agent, and search among the Pokemon that will not catch who is closest, and do the same for him.  
When you have finished handling all the agents, make a move () and so on until the end of the game. In order not to do too many move actions wait for a few milliseconds.




## The game performance:
![](https://github.com/mor234/Ex2/blob/main/images/grades.png)


