The whole setup of the game is decoupled from the main core mechanics. This means that it is possible to use the standard [[ Game Rules ]] but with completely different scenarios, maps, and units. This can be achieved by changing the content of the [`config`](/IDSIA/NewTechnoWar/tree/master/code/config) folder.

*Note that a version of config files are also located in the `test` folder. These files are used to configure the test environment and it is a subset of the complete configuration files.*


## File format

In this folder are structured and collected a number of [`YAML`](https://yaml.org/) files. This format was chosen since it is easy to write and simple to understand by humans that does not have the knowledge of a computer scientist.


## Folder structure

The structure of the `config` folder is fixed and it contains the following other folders:

* `figures`: defines all the types of figures that are available;
* `maps`: defines the available battlegrounds;
* `scenarios`: defines all the available scenarios (a composition of map and figures);
* `status`: defines the possible status of a figure and the effect on them;
* `terrains`: defines the types of terrains that can be used in the maps;
* `weapons`: defines the types of equipment and weapons available to the figures.
