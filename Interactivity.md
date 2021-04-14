When using an *human* agent, it is possible to interact with the game and give order or place units. Human interaction is completely free: there is no check on the validity of moves done by a Human. This capability is intended for testing purposes.

## Information panel

<img src="/IDSIA/NewTechnoWar/blob/master/docs/pass.png" alt="The information panel for a red Human player." width="400" />

When playing as a human, below the agent name there is an information panel that shows the current action to perform and a *Pass* button that can be used to give a pass order.



## Giving orders

<img src="/IDSIA/NewTechnoWar/blob/master/docs/interactive.png" alt="Giving orders." width="400" />

The figure above shows the *descriptor* of a unit: this is the box inside the yellow border on the image. When the mouse hovers a descriptor, the border is highlighted in yellow and the relative figure mark is also highlighted in yellow.

By moving the mouse over a unit descriptor, the relative unit in the board will be highlighted. To give order interact with the descriptor then on an hexagon on the board (move order) or on the weapon icons then on another unit descriptor (attack order).

Units with a desaturated colour as descriptor (like in the figure) can perform actions, while units with full saturated colour cannot. This does not include response actions.

If the GUI does not react to the order, then the order was not performed or it was not valid. Repeat the order to issue a new one.

If the order is accepted, the GUI will proceed to the next step.



## Placement and move command

When there is an area on the board with the same colour of an agent, the agent can place units. While computer based agents will perform the placement after the first *step*, human agents can place their units by giving a move command.

A move command is performed by clicking on a descriptor (pay attention to **not** click on a weapon) then on a free hexagon on the board. During placement stage, multiple move command can be performed.

Once placement is done, press the *step* button to start the game.


## Attack and Response

Attack and response orders are performed in the same way. Click first on the icon of the weapon you want to use, then click on the *descriptor* of an enemy unit. This will perform the action.

## Pass

Currently there are multiple ways to perform a pass.

* Click on the *step* button.
* Click on the *pass* button below the information panel. This can be used to skip responses.
* Click first on a descriptor of a figure then on the *pass* button. This will give a *pass order* to a specified unit.
