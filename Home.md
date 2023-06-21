# Agents variables tests
## Description
In artificial intelligence, an agent is a computer program or system that is designed to perceive its environment, make decisions and take actions to achieve a specific goal or set of goals. The agent operates autonomously, meaning it is not directly controlled by a human operator (Sahil Bansall 2023). There exists a multitude of agents, in this case I'm making and comparing agents who play connect 5. I chose this game because the game is in my opinion a good middle ground between a simple game such as Tic-Tac-Toe and a behemoth such as Chess. 
Ai comes in many forms, such as Neural Networks, Machine learning and Algorithms. I chose to tackle the problem of connect 5 with Algorithmic agents. 
In the field of Algorithmic agents there are two famous tree search algorithms to tackle problems in board games called Minimax and Monte Carlo Tree search. They are called Tree searches because the game states can be visualized in a sort of top-down tree with branches as seen below.

![image](https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/56d506f7-ec9a-454f-b55a-9278d43ba9fc)

Image retreived from Philip Muens (2023)

Minimax requires an evaluation score to calculate the effectiveness of its scores. However the game connect 5 is a bit tough to give arbitrary scores. It either results in a draw, win or loss. The Monte Carlo Tree Search algorithm proves better for this solution.
Within this algorithm there are some variables which can determine the succes of such an algorithm.
* Sample size, the amount of games the algorithm will compute its win/loss ratio on.
* Search Depth, the amount of moves the AI will look forward inside one sample by following a set of random or predefined moves.

The values which can be measured are as follows
* Win/Loss/Draw rate against other algorithms.
* The amount of time it takes for a computer to calculate its move.

**Evaluation proposal:** Create one or multiple Agents which plays connect 5 against other agents. Evaluating its win/loss ratios and calculation time against each other with varying sample sizes and search depths.

## Benchmark
As connect 5 is a game which can have a result of either a win or a loss in one move at the correct time, I thought of benchmarking a true random vs a greedy algorithm to see if there is luck involved or an algorithm can be trained.
![image](https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/c91ebd8c-7824-4f40-9d34-070dfc0febc9)


The greedy algorithm checks for all moves if it is either directly winning or directly prevents losing, this then in turn plays that move. 
The sample size of these games are 200 games, as one can see, the true random player "only" had 3 wins which means it had set up a construction where the loss could not be prevented with one move.


![image](https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/db06f6f8-cc7f-4dff-bb6b-7ee4c518e8f0)






## References
Sahil Bansall (2023) Agents in Artificial Intelligence. Retreived on June 21 2023 from https://www.geeksforgeeks.org/agents-artificial-intelligence/

Philipp Muens (2023) Minimax and Monte Carlo Tree Search. Retreived on June 21 2023 from https://philippmuens.com/minimax-and-mcts