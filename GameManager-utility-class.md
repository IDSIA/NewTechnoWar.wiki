The [`GameManager`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L22) is an utility class. Its goal is to update the [`GameState`](/IDSIA/NewTechnoWar/blob/master/code/core/game/state.py#L14) in a definitive way, though it can also work on copies. To manipulate in a safe way the `GameState`, use an instance of this class. This class does not contains any information: everything change is an update to the `GameState` object.

For testing purposes, i.e. when an agent wants to see the consequences of an action, use the [`activate()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L325) method. This method will create *a deep copy* of the `GameState` object before apply the changes to it.

Otherwise, to apply in a definitive way the changes of an action to the state, use the [`step()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L359) method.

The methods [`buildMovements()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L74), [`buildAttacks()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L191), [`buildResponses()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L222), [`buildSupportAttacks()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L260), [`buildActionsForFigure()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L273), [`buildResponsesForFigure()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L291), [`buildActionsForTeam()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L301), and [`buildResponsesForTeam()`](/IDSIA/NewTechnoWar/blob/master/code/core/game/manager.py#L313), can be used to create different kind of actions.

The other methods are used by the `MatchManager` class to control the development of a match.
