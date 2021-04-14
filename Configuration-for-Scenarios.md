This configuration file defines the scenarios available. A scenario is a combination of all the other configuration files in a unique playable match.

Example: [`ScenarioJunction.yaml`](/IDSIA/NewTechnoWar/blob/master/code/config/scenarios/ScenarioJunction.yaml)

```yaml
scenario:
```
This specifies that in this configuration files are contained definitions for a scenario. This must be included in all files of this folder.

```yaml
  Junction:
```
This is the internal name associated with this scenario. This name can be used to instantiate in the code a new match with the [`buildScenario()`](/IDSIA/NewTechnoWar/blob/master/code/core/scenarios/functions.py#L108) function.

```yaml
    map: GameBoardJunction
```
Map name defined as in the [[ Configuration for Maps ]] page.

```yaml
    red:
```
Definitions of available resources for the `red` player. The same thing is valid for the other player by changing `red` in `blue`.

```yaml
      figures:
        - rTank1:
            type: Tank
            position: [ 8, 17 ]
            color: orange
            status: HIDDEN
            loaded:
              - rInf11:
                  type: Infantry
              - rInf12:
                  type: Infantry
```
Available figures for the player. This is a list of blocks as above where:

* `rTank1`is the name of the figure.
* `type` is the name of the figure as defined in the page [[ Configuration for Figures ]].
* `position` is the starting hexagon `[ x, y ]`.
* `color` is the group of unit this figure is into. The player can chose with which group start the game between the available groups.
* `status` initial status of the figure as defined in the page [[ Configuration for Status ]].
* `loaded` defines the units already loaded in the figure (if possible). Loaded units are defined only by the name (e.g. `rInf11` and the `type`).

```yaml
      placement:
        - region: "28, 32:38"
        - region: "29, 24:38"
        - region: "30, 18:37"
```

If an initial placement zone for the player is available, there can be defined. 

It is possible to use the same fill-in functions explained at the end of the [[ Configuration for Maps ]] page.

```yaml
      objectives:
        reach_point:
          - [ 39, 29 ]
          - [ 40, 29 ]
        defend_point:
          - [ 30, 30 ]
        eliminate_opponent:
        max_turn: 10
```
List of objectives of the scenario. The objectives define some particular internal values used by the agents in their optimizations.

Available objectives are:

* `reach_point` accepts a list of position `[ x, y ]`. In this objective the player must reach one of the indicated points and keep it until the end of the turn.
* `defend_point` accepts a list of position `[ x, y ]`. Same as `reach_point` but opposite: the player must avoid that an enemy unit reach the indicated points. Sometime while `red` player has `reach_point` as an objective, the `blue` has the `defend_point`, both with the same positions.
* `eliminate_opponent` has no parameters. It is a standard goal of eliminate all the enemy units. Both player should always have this goal.
* `max_turn`: accepts a value smaller than 12. It puts a time limit on the game. The player that has this objective wins when the indicated turn is reached.

The game ends when at leaste one of the goals is reach.
