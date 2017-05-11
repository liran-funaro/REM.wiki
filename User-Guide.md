# Features:
An interface for graph generation from given experiments file.

- Interactive file explorer for easier experiment selection
- Load preset: allow the user to load a preset per experiment – selecting a preset from a list and generating a graph from it in a single click.
- Create preset: allow the user to create a new graph preset from available graph models (line, step, heatmap etc..).
- Save preset: allow the user to save the selected parameters as a preset for other users to use.
- Plugin system:  allow the user to define their own graph model by writing their own plugin in python.
- Allow the user to define fields as "filter by value", which upon selection will display an additional input field- allowing the user to select by value.   Select-by-value Fields can define a single or multiple selections.
- Generated graphs are also saved as a JSON (under the "exports" sub-directory)
- Generated graphs are interactive on the browser- allowing zoom/pan etc and can be saved as a png.
- Database files (SQLite) holds the models and presets, and can be moved between machines to retain models/presets information.

### How to run:
To run the server, goto the directory containing ```server.py``` and run: ```python server.py```.

In the config file, you can define the starting directory (for the file browser) and the port to use.

Proceed to the site accordingly (e.g. "localhost: 5000&",  or "192.0.0.5:6000", etc) using a modern browser (not IE).

Once the server is up, go to the website (as defined in the config file)
The system will look like so:

![initial screen](https://raw.githubusercontent.com/nulman/REM/master/docs/images/initial_screen.png)

***

## 1: The file explorer
On the left side of the screen, you will see the file explorer.
Double-click a folder to see its contents, click the "up" arrow to go up 1 directory.
Once you have located the data file you wish to work with, click "ok" (or double click it).

## 2: Parameter Selection
Once you have selected a file the system will move to the parameter selection tab.
There you can either create your own preset or load an existing one.

![parameters section](https://raw.githubusercontent.com/nulman/REM/master/docs/images/generation_interface.png)

### 2.1: Create new
"Create New" will display the current plugins the system has.
The plugins define a graph model and input parameters.
Select the graph model to view to parameters it needs.

You can then either click "OK" to generate the graph and view it, or save the selected parameters and model as a new preset.

#### 2.1.1: Save

![save preset](https://raw.githubusercontent.com/nulman/REM/master/docs/images/save.png)

If you select "save" a window will pop up where you can define your present name.

**note**: The names are unique, so if you select a name that already exists it will overwrite the existing one.

### 2.1 : Load

![load preset](https://raw.githubusercontent.com/nulman/REM/master/docs/images/load.png)

The load tab allows you to quickly select saved presets and load them to graph display.


## 3: Graph Display
Upon selecting an existing preset (from load) or selecting new graph parameters (from create) you will be transferred to the Graph Display tab.

![graph display](https://raw.githubusercontent.com/nulman/REM/master/docs/images/graph.png)

Here you can view an interactive version of the graph, along with options to pan, zoom, display data on hover and save as image.