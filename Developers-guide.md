# Introduction

This is development guide is intended to contains diagrams and explanation that are difficult to explain using in code comments.

Although the majority of the code is covered by comments and follows a descriptive code-style, some diagrams are needed, hence the scope of this document.



# GameManager utility class

The [`GameManager`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L22) is an utility class. Its goal is to update the [`GameState`](/IDSIA/NewTechnoWar/blob/master/code/core/game/state.py#L14) in a definitive way, though it can also work on copies. To manipulate in a safe way the `GameState`, use an instance of this class. This class does not contains any information: everything change is an update to the `GameState` object.

For testing purposes, i.e. when an agent wants to see the consequences of an action, use the [`activate()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L325) method. This method will create *a deep copy* of the `GameState` object before apply the changes to it.

Otherwise, to apply in a definitive way the changes of an action to the state, use the [`step()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L359) method.

The methods [`buildMovements()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L74), [`buildAttacks()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L191), [`buildResponses()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L222), [`buildSupportAttacks()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L260), [`buildActionsForFigure()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L273), [`buildResponsesForFigure()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L291), [`buildActionsForTeam()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L301), and [`buildResponsesForTeam()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L313), can be used to create different kind of actions.

The other methods are used by the `MatchManager` class to control the development of a match.



# MatchManager class state-machine

A *match* is defined as following:

* The match is a collection of turns.
* In each turn the players activate all their units once and they can respond with their units at maximum once. First goes red player, then blue player.
* When all the figures are activated, the match goes to the next turn and the unit status is reset.

TODO

The figure above shows the state transition diagram of the [`MatchManager`](/IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#L37) class. This class has the main purpose of manage a whole match. The structure of the match is decomposed into a state machine.

An utility function [`buildMatchManager()`](/IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#L18) is available to setup this object in the correct way: in this function is required to pass as argument the *string value* of the classes to instantiate. This is a consequence of the web interface and the interaction with humans.
	
The state machine begin with an **initialization** step. Then the first action is an update action. After that, the state machine goes in *check* mode: it checks the current status and decide where to go next. The possible outcomes are four: if there was a *Shoot* or *Move* action (but not a response), a **response** is possible; if there are still figures that can be activated, there will be a **round** step; if the goal of the scenario is achieved, then the match will **end**; otherwise, the only possible remaining state is a turn **update**. All other states step back to **check** with the exception of the **end** state.

The class offers some utility methods, as example:
	
* [`nextStep()`](/IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#L234) will move the state-machine forward of one step.
* [`nextTurn()`](/IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#L239) will move the state-machine forward until the turn change (an update happens).
* [`play()`](/IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#L327) to run a complete game without interruption or control until a winner is declared.


# Players and Agents

The idea for the *Agents* and the *Players* is to use a common interface [`Agent`](/IDSIA/NewTechnoWar/blob/master/code/agents/interface.py#L10) that can be easily used by the `MatchManager`. This interface is composed following methods:

* [`chooseAction()`](/IDSIA/NewTechnoWar/blob/master/code/agents/interface.py#L73)
* [`chooseResponse()`](/IDSIA/NewTechnoWar/blob/master/code/agents/interface.py#L83)
* [`placeFigures()`](/IDSIA/NewTechnoWar/blob/master/code/agents/interface.py#L93)
* [`chooseFigureGroups()`](/IDSIA/NewTechnoWar/blob/master/code/agents/interface.py#L105)

Although the first two look similar, they need to be differentiated because the *response* state offers the possibility to skip the generation of an action. This possibility is something that the Player or Agent need to keep in mind during the design stage.

In the case that something is not doable, i.e. skip the *response* action or if a figure does not have action doable, please raise the `ValueError` exception in order to inform the `MatchManager` that there will not be an action available.

There could be the possibility that some scenarios require an initialization step. In this step the Player or Agent need to think on how to setup their figures. There are three possible situations that need to be considered: the units are set; the units are already placed but the Player need to choose which positions to use; the units are not set but there is an area where the units can be placed.

The methods `initialize()` and `chooseFigureGroups()` are intended to be used to fulfill this task and respectively initialize the units in a placement zone, or choose between groups of already placed units.

Please, check the [`agents.adversarial.RandomAgent`](/IDSIA/NewTechnoWar/blob/master/code/agents/adversarial/dummy.py#L13) class for an example of implementation of a random player and on how to properly implement these functions.



# Code usage example

## Configuration files

Please refer to the [[configuration]] page for this part.

## Scenario

The available maps depend on the current configuration files. A scenario is composed by a static part, the [`GameBoard`](IDSIA/NewTechnoWar/master/code/core/game/board.py#L13), and a dynamic part, the [`GameState`](/IDSIA/NewTechnoWar/master/code/core/game/board.py#L14). You just need to know the name of the scenario to load:

```python
board, state = buildScenario('Junction')
```

## Agents

To play a game you need two agents: one for the **red** player and one for the **blue** player.

### Standard agents

Simple agents can be instantiated directly.

```python
red = GreedyAgent(RED, seed=seed)
blue = GreedyAgent(BLUE, seed=seed)
```

Depending on the agent, there could be some parameters available.

```python
red = AlphaBetaAgent(RED, maxDepth=3)
blue = AlphaBetaAgent(BLUE, maxDepth=3, timeLimit=20)
```

### Agents based on Machine Learning

All agents that are build using Machine Learning techniques need to load the model(s) from disk. This is managed by the agent itself, but you need to specify the path to the required model files. The model files can be very specific for a particular scenario or generic.

```python
red = ClassifierAgent(RED, 'models/Junction_cls_red.joblib', seed=seed)
blue = ClassifierAgent(BLUE, 'models/Junction_cls_blue.joblib', seed=seed)

red = RegressionAgent(RED, 'models/Junction_reg_red.joblib', seed=seed)
blue = RegressionAgent(BLUE, 'models/Junction_reg_blue.joblib', seed=seed)
```

Some other ML-agents require multiple files to works. 

```python
red = RegressionMultiAgent(RED,
                           'models/Junction_red_attack.joblib',
                           'models/Junction_red_move.joblib',
                           'models/Junction_red_pass.joblib',
                           seed)
blue = RegressionMultiAgent(BLUE,
                            'models/Junction_blue_attack.joblib',
                            'models/Junction_blue_move.joblib',
                            'models/Junction_blue_pass.joblib',
                            seed)
```

## Play a Match

The `MatchManager` is the object that is in charge of control the evolution of a game with the given agents.

```python
mm = MatchManager('', red, blue, board, state, seed=seed)
mm.play()
```


## Collect Data

After a game ended, it is possible to collect some information from the `MatchManager` object itself, like the winner.

```python
    logger.info('winner: ', mm.winner)
```

Utility functions can help convert the recorded history of actions in a Pandas `DataFrame`.

```python
    # it is also possible to get information on the history of played actions...
    actions_cols = vectorActionInfo()
    actions_data = [vectorAction(x) for x in mm.actions_history]

    df_actions = pd.DataFrame(columns=actions_cols, data=actions_data)
```

Or also the evolution of the `GameState`s.

```python
    states_cols = vectorStateInfo()
    states_data = [vectorState(x) for x in mm.states_history]

    df_states = pd.DataFrame(columns=states_cols, data=states_data)
```

Or vector informations on the `GameBoard`.

```python
    board_cols = vectorBoardInfo()
    board_data = [vectorBoard(board, s, a) for s, a in zip(mm.states_history, mm.actions_history)]

    df_board = pd.DataFrame(columns=board_cols, data=board_data)
```

And is also possibly to collect from the agents the data recorded using the `register()` method.

```python
    df_red = mm.red.createDataFrame()
    df_blue = mm.blue.createDataFrame()
```