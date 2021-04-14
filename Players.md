The available players, in the moment of writing this wiki, are the following:

## [Human](https://github.com/IDSIA/NewTechnoWar/blob/master/code/agents/interactive/interactive.py#L10)
An interactive player controlled by an human. It is possible to give order to the troops of this team using a mouse.

## [RandomAgent](https://github.com/IDSIA/NewTechnoWar/blob/master/code/agents/adversarial/dummy.py#L13)
An agent played by the computer.

It will always play a random actions between the available actions.

## [GreedyAgent](https://github.com/IDSIA/NewTechnoWar/blob/master/code/agents/adversarial/greedy.py#L20)
An agent played by the computer. 

It will find the optimal action to perform to achieve the goal of the scenario between the available actions.

## [AlphaBetaAgent](https://github.com/IDSIA/NewTechnoWar/blob/master/code/agents/adversarial/alphabeta.py#L18)
An agent played by the computer. 

It will find the optimal action to perform using the AlphaBeta-pruning algorithm.