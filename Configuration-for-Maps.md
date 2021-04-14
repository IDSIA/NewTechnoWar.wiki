This configuration defines the properties of a map (or board). A *map* is a rectangular subdivision of the space where each rectangular is considered as an hexagon. Each hexagon can have an associated type of terrain.

Examples: [`GameBoard.yaml`](/IDSIA/NewTechnoWar/blob/master/code/config/maps/GameBoard.yaml), [`GameBoardJunction.yaml`](/IDSIA/NewTechnoWar/blob/master/code/config/maps/GameBoardJunction.yaml)

```yaml
board:
```
This specifies that in this configuration files are contained definitions for the boards. This must be included in all files of this folder.


```yaml
  GameBoardJunction:
```
This is the internal name associated with this map. This name can be used as a reference from other configuration file.

```yaml
    template: GameBoard
```
In this case, with the `template` keyword we want to apply the changes on the board defined by the name `GameBoard`. If, as an example, we want to use the `GameBoardJunction` as a template in another configuration file, we would type `template: GameBoardJunction`.

```yaml
    shape: [ 52, 42 ]
```
The shape of a map is a list of 2 elements: `[ width, height]`.

```yaml
    default: OPEN_GROUND
```
It is possible to assign a default type of terrain for all the hexagon in a map. In this case we set that all the hexagons will start with the `OPEN_GROUND` type.

```yaml
    terrain:
      TREE:
        - region: "16, 20:23"
        - region: "21, 24:27"

      ROAD:
        - line: [ 15, 27, 21, 24 ]
        - line: [ 20, 25, 21, 25 ]
```
Under the `terrain` keyword are defined the different kind of terrains for particular hexagons. The name of the terrains, in this case `TREE` and `ROAD`, are the names defined the file described in [[ Configuration File Terrains ]].

To simplify the coloring of the map, we have two utility functions:

* `region` defines a rectangular zone. It accepts a string value where we use the [slice syntax of Python](https://python-reference.readthedocs.io/en/latest/docs/brackets/slicing.html) to delimit the zone. In the example, `"16, 20:23"` means *all the hexagons starting from (16,20) up to (16,23)".

* `line` defines a line between two points. It accepts a listo of 4 values: `[start_x, start_y, end_x, end_y]`. Note that this function will draw a line between the `start` and `end` hexagons and that this line is not perfectly straight: it will be adapted to fit the best sequence of hexagons that connects the two points, in a more or less straight way.