This is a summary of the game rules that are currently implemented in the current version of the game.

## Players

We have two players: 

* `red`
   * It has an offensive objective (reach a point, eliminate the opponent)
   * It has an higher chance to hit in the beginning of a match.
   * Depending on the scenario, sometimes more units.
   * Its tactic is to be *aggressive*.

* `blue`
   * It has a defensive objective (defend a point, wait until a given turn)
   * It has an higher chance to hit at the end of a match.
   * Depending on the scenario, it has less units and they start hidden.
   * Its tactic is to be *passive*.

## Game Structure

The game structure can be described by the following psudocode:

```python
For each Turn:​
    do {​
        Red activates a unit (red always first of Turn to move)​
            Blue can choose to respond​
        Blue activates a unit​
            Red can choose to respond​
    } Until: all units have been activated​

    At the end: update the status of the game​
        All the units can be activated again​
        Reset all the STAT to their default​
```

## Game status

### Turn parameters​

The parameters that depends on the turn are the following:

* `Turn`: goes from 1 to 12​.
* `End` (Endurance):​ Simulates the troop fatigue​. Values go from 0 t0 3.
* `ATK INT` (Intelligence Attack, for **red**):​ Simulates the knowledge of attackers and grant an initial bonus​. Values go from 6 to 4​.
* `DEF INT` (Intelligence Defense, for **blue**):​ Simulates the knowledge of defenders and grant a final bonus​. Values go from 0 to 4​.

### Unit

A unit is an `infantry` or a `vehicle​``.

* *Infantry*
   * Is composed by 4 "soldiers";
   * Each soldier has 1 HP;
   * Each soldier has 1 `Assault Rifle` + 1 of [`Machine Gun`, `Anti-Tank`, `Mortar`, `Grenade`]​;
   * If a soldier dies, the unit loose the special weapon he was using​;
   * Has up to 4HP max​;
   * Has up to a total of 5 weapons​.

​* *Vehicle*
   * Composed by 1 vehicle​;
   * Has only 1 HP​;
   * Only Cannon and Anti-Tank can do damage (invulnerable to other weapons)​;
   * Can transport units​.