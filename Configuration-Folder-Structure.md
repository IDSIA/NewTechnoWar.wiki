The structure of the `config` folder is fixed and it contains the following other folders:

* `figures`: defines all the types of figures that are available;
* `maps`: defines the available battlegrounds;
* `scenarios`: defines all the available scenarios (a composition of map and figures);
* `status`: defines the possible status of a figure and the effect on them;
* `terrains`: defines the types of terrains that can be used in the maps;
* `weapons`: defines the types of equipment and weapons available to the figures.

The configuration files are read in the following order: `terrains`, `maps`, `weapons`, `status`, `figures`, `scenarios`.