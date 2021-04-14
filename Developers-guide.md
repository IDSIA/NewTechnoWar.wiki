# Introduction

This is development guide is intended to contains diagrams and explanation that are difficult to explain using in code comments.

Although the majority of the code is covered by comments and follows a descriptive code-style, some diagrams are needed, hence the scope of this document.



# GameManager utility class

The [`GameManager`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L22) is an utility class. Its goal is to update the [`GameState`](/IDSIA/NewTechnoWar/blob/master/code/core/game/state.py#L14) in a definitive way, though it can also work on copies. To manipulate in a safe way the `GameState`, use an instance of this class. This class does not contains any information: everything change is an update to the `GameState` object.

For testing purposes, i.e. when an agent wants to see the consequences of an action, use the [`activate()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L325) method. This method will create *a deep copy* of the `GameState` object before apply the changes to it.

Otherwise, to apply in a definitive way the changes of an action to the state, use the [`step()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L359) method.

The methods [`buildMovements()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#74), [`buildAttacks()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#191), [`buildResponses()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#222), [`buildSupportAttacks()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#260), [`buildActionsForFigure()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#273), [`buildResponsesForFigure()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#291), [`buildActionsForTeam()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#301), and [`buildResponsesForTeam()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#313), can be used to create different kind of actions.

The other methods are used by the `MatchManager` class to control the development of a match.



# MatchManager class state-machine

A *match* is defined as following:

* The match is a collection of turns.
* In each turn the players activate all their units once and they can respond with their units at maximum once. First goes red player, then blue player.
* When all the figures are activated, the match goes to the next turn and the unit status is reset.

TODO

The figure above shows the state transition diagram of the [`MatchManager`](IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#37) class. This class has the main purpose of manage a whole match. The structure of the match is decomposed into a state machine.

An utility function [`buildMatchManager()`](IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#18) is available to setup this object in the correct way: in this function is required to pass as argument the *string value* of the classes to instantiate. This is a consequence of the web interface and the interaction with humans.
	
The state machine begin with an **initialization** step. Then the first action is an update action. After that, the state machine goes in *check* mode: it checks the current status and decide where to go next. The possible outcomes are four: if there was a *Shoot* or *Move* action (but not a response), a **response** is possible; if there are still figures that can be activated, there will be a **round** step; if the goal of the scenario is achieved, then the match will **end**; otherwise, the only possible remaining state is a turn **update**. All other states step back to **check** with the exception of the **end** state.

The class offers some utility methods, as example:
	
* [`nextStep()`](IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#234) will move the state-machine forward of one step.
* [`nextTurn()`](IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#239) will move the state-machine forward until the turn change (an update happens).
* [`play()`](IDSIA/NewTechnoWar/master/code/agents/matchmanager.py#327) to run a complete game without interruption or control until a winner is declared.