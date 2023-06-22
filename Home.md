# Agents variables tests
## Description
In artificial intelligence, an agent is a computer program or system that is designed to perceive its environment, make decisions and take actions to achieve a specific goal or set of goals. The agent operates autonomously, meaning it is not directly controlled by a human operator (Sahil Bansall 2023). There exists a multitude of agents, in this case I'm making and comparing agents who play connect 5. I chose this game because the game is in my opinion a good middle ground between a simple game such as Tic-Tac-Toe and a behemoth such as Chess. 
Ai comes in many forms, such as Neural Networks, Machine learning and Algorithms. I chose to tackle the problem of connect 5 with Algorithmic agents. 
In the field of Algorithmic agents there are two famous tree search algorithms to tackle problems in board games called Minimax and Monte Carlo Tree search. They are called Tree searches because the game states can be visualized in a sort of top-down tree with branches as seen below.

<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/56d506f7-ec9a-454f-b55a-9278d43ba9fc" height=50% width=50%/>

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

<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/c91ebd8c-7824-4f40-9d34-070dfc0febc9" height=50% width=50%/>


The greedy algorithm checks for all moves if it is either directly winning or directly prevents losing, this then in turn plays that move. 
The sample size of these games are 200 games, as one can see, the true random player "only" had 3 wins which means it had set up a construction where the loss could not be prevented with one move.


<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/db06f6f8-cc7f-4dff-bb6b-7ee4c518e8f0" height=50% width=50%/> 


This is a full depth 80 samplesize vs the greedy algorithm used in the first benchmark. It seems there is litle to no luck involved anymore, so now we established an algorithm works against the greedy AI. Now it's time to change the variables and see how the values change. The full depth plays every board untill there is a winner or there is no more moves left. 

## Agent vs Agent
### Full depth 20 samplesize vs full depth 40 samplesize
First it's time to see how a broader size impacts calculation time and scores. I've set the full depth 40 samplesize versus a full depth 20 samplesize.
This means double the samples.

<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/fc124073-bedc-4955-9471-a3fe34189a46" height=50% width=50%/><img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/0d0f8fad-f69d-4dfa-a9bd-20439b1ebf01" height=50% width=50%/><img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/4e0990b7-f345-47df-a205-a68012952b34" height=50% width=50%/>

### Analysis

As seen in the first graph, it's the average calculation time per move in a round. Calculated by dividing the total time taken per agent by the amount of moves. The grey lines are the difference between Agent 1 and Agent 2. The expectations is that when a samplesize doubles, the calculation time also doubles. If this was the case, the grey line would be more of a line instead instead of what this shows. The average amount of moves in a game is 19 moves. The win rate however is interesting, it "only" manages to win more slightly more than 60% of the games, while having double the calculation power. 

### Full depth 80 samplesize vs full depth 160 samplesize
<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/fc124073-bedc-4955-9471-a3fe34189a46" height=50% width=50%/><img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/96cbe2ee-2ad0-40ef-8c94-d4be953c7800" height=50% width=50%/><img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/6eaa010c-1b67-43c5-8883-335a7777dd6f" height=50% width=50%/>

## Analysis
The win rate increased comparatively more in percentages than in the above mentioned scenario. This is probably the case because of the 81 available moves, a random game difference of 80 is more impactful than 20 to 40. The same expectation is concluded on how the calculation time is done. However the average deviation between two times the full depth versus one time full depth 160 is around 2.6 seconds. One thing that stood out is that the amount of games was significantly lower, 12.76 moves per game instead of 19. It seems the algorithm is better in finding a way instead of preventing one.



### Full depth 80 samplesize vs 10 depth 80 samplesize
Testing how a different samplesize influences the outcome and calculation time of a game. 

<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/ceb61681-3e2b-48fe-958b-a00ae9178fca" height=50% width=50%/>
<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/2dcb5227-e780-43d6-9008-5b1d7a346c7a" height=50% width=50%/>

## Analysis
As expected, the full depth is way better, it wins 85% of its matches, than a 10 depth one. However the 10 depth one is on average 4 times faster. 
This indicates depth size does influence winning. The number of matches which lasted 10 moves or less (the search depth) was 19. 23 rounds had 11 or more moves, 40 rounds had 12, and 52 had 13. It was quite median heavy. Therefore, in the rounds that were even chances, it was a 50/50 win percentage in which it was slightly lucky to get 30 wins.

### 5 depth 80 samplesize vs 10 depth 40 samplesize
To see how depth and samplesize relates I chose
I chose this samplesize because a size difference of 40 should be in the middle of 61% and 74% (previous tests) of around.
win rate and calculation time.

<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/40dda732-13a1-4c5b-8928-768834a4bed9" height=50% width=50%/>
<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/63b7c56b-2503-47d7-8aec-c742bcc46e18" height=50% width=50%/>

## Analysis
The calculation time was very interesting though, as you can see it is nearly identical for both samples. However the win percentage favors more depth in this case instead of samplesize. I suspect the effectiveness will decrease, at a certain level since the average game length on these samples were ~19 moves. 

## Calculation per move graph

As expected, once the amount of number of moves decreased the calculation per move was declining linearly. 
Having to calculate 40 moves instead of 80 is around double the speed. The instantaneously ones are the Greedy's agent behaviour of directly playing a winning move vs directly playing a losing move.

<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/6626e812-bf24-4859-ada3-8574baf4f69b" height=50% width=50%/> 

## 
The win/loss/draw of a 10 depth 80 samplesize versus samplesizes respective to the X-axis. The trend you see here, that luck is still involved, there is a clear indication of samplesize vs strength.
<img src="https://github.com/PieterJSchreurs/AdvancedToolsAi/assets/12029708/ead21905-ac54-4b2f-aba0-d00d24b291a5" height=50% width=50%/>

## Noteworthy
By visually looking at the matches there were a few things that were interesting. The AI on a non-full depth search mostly favours to begin at the first node (top,left). This is probably because it's the first "best score" it encounters. This can be improved by giving a move more points if it has more free space on every tile around it, so it can play a stone at each point around it. 
A full depth 750 samplesize was able to beat a human, calculations however took quite long. It is still dumb however, it does not prevent a win from the player if the player goes first. By connecting 3 in a row and having a free space on each side, it must place the next tile in the row. It was not able to do this reliably, it only focuses on it's own win.

## Improvements
The algorithm can be made way better, mostly in the evaluation calculations. At the moment it only recognizes a win or a loss for its point total, while not actively preventing a loss once the opponent has 3 connected stones. Additional values for evaluation could include:

* Open Lines: Assess the number of open lines (rows, columns, and diagonals) that can potentially lead to winning combinations. States with more open lines for the AI player can be assigned higher values.

* Connection Strength: Evaluate the strength of connections formed by the AI player's pieces. Consider patterns like pairs, triplets, or quadruplets of adjacent pieces. Assign higher values to states where the AI player has stronger connections.

* Defense: Account for defensive positions that block the opponent's potential winning moves. Assign higher values to states where the AI player has stronger defensive positions.

* Center Control: Give importance to occupying central positions on the board, as they provide more opportunities for expansion and control. Assign higher values to states where the AI player occupies the center.


## References
Sahil Bansall (2023) Agents in Artificial Intelligence. Retreived on June 21 2023 from https://www.geeksforgeeks.org/agents-artificial-intelligence/

Philipp Muens (2023) Minimax and Monte Carlo Tree Search. Retreived on June 21 2023 from https://philippmuens.com/minimax-and-mcts