# REM - Reasonable Experiments Manager
# Developer Guide

# General Description
The Graph Generation System was designed to provide an interface for graph generation based on experiment data, using a client-server web interface.

The user can connect to a website, select a specific experiment,  select a graph model and parameters, and display a graph.

The graphs are generated using the [Bokeh](http://bokeh.pydata.org/en/latest/) library in python and are interactive- allowing zoom pan and save operations.

The system also allows to save/load/delete presets per experiment file, as well as an option to define your own plugin.

### Definitions
 - **Experiment file** – a file containing the experiment data
 - **Model** – a type of graph.  E.g. – line, heat map, step etc
 - **Input Parameters** – the input fields with the available options.  Defined per model. (e.g.  dropdown menu with all the machine names)
 - **Selected parameters** – the parameters selected by the user from the input parameter (e.g. "time_stamp")
 - **Preset** – contains a name, the graph model, and the selected parameters (e.g. line, time_stamp, performance)
 - **Graph** – a visual representation of the selected model and input parameters
 - **Plugin** – a python file which can be written by the user.  Contains a definition for a graph model and input parameters

# Front End (javascript)
## File Explorer (```file-explorer.js```)
The explorer is created using the [jsTree](https://www.jstree.com/) library.
It works by first contacting the server for the initial creation- this provides the root directory and the files and folders that are in it.
Then upon user selection, if the user double-clicked on a folder an update request is sent to the server and the tree's data is updated with the new directory's information.
In order to support "1 up" functionality, the directory's path is saved as a global variable.

#### Functions

```javascript
function drawTree(data)
```
Draws the initial tree with the data received from the server - called once

```javascript
function updateTree(data)
```
Updates the tree with new data

```javascript
function callListdir(url,successFunction)
```
Makes a request to the server to get the tree information with the given URL.
If the request was successful, the success function is then called.

```javascript
function isValid(node)
```
Checks that the selected id is indeed a file-type.

```javascript
function sendExperimentToServer()
```
Sends the selected experiment path to the server to get the experiment parameters.
Upon success, moves to ```handleParameters()``` which generates the corresponding UI.


#### Global variables

```javascript
var currDir
```
Holds the current directory (as a list).

## Parameter Selection (```parameter-handling.js```)
The experiment parameters that were received from the server are used to generate the input UI elements dynamically.

The response from the server appears in the following format:

**Cols**: Contains all the column names from the experiment file.

```javascript
cols: ["arguments", "arguments-description", "avg",
       "cache-auction-round", "cache-auction-time",
       "cache-bid",…]
```

**models:** a dictionary of the available models. 
The key is the model name, and the value is the model input parameters.
This is a nested dictionary.

```javascript
models:{,…}
```

To further explain we can use **Line** as an example.

**Line** is the key and the name of the model.
Its value is a dictionary,  each key is a field.
For example: ```x_axis``` – which has ```"filterByValue" = false```.
This indicates that the field will not allow an option to select a specific value (for example,  time_stamp,  you will not be able to select a specific timestamp like 1,2,3 etc).

```javascript
Line:{
  x_axis: {
    type: "single",
    filterByValue: false
  },
  y_axis: {
    type: "single",
    filterByValue: false
  },
 …
}
```

**```group_by```** has ```"filterByValue" = true```,
so upon selection, a second field will be created and displayed, containing the values of the selected column.

When ```"filterByValue" = true```, the type of field to be created will appear under ```"type"```.
```type="single"``` will display a single selection drop-down menu.
```type="multiple"``` will display a list where multiple values can be chosen.

Finally, a model descriptor will look something like this:

```javascript
group_by: {
  type: "multiple",
  filterByValue: true
}

x_axis: {
  type: "single",
  filterByValue: false
}

y_axis: {
  type: "single",
  filterByValue: false
}
```

Here are other models for example.

```javascript
Boxplot: {
  x_axis: {
    type: "single",
    filterByValue: false
    },
  y_axis: {
    type: "single",
    filterByValue: false
  },
  …
}

Heat: {
 x_axis: {
   type: "single",
   filterByValue: false
 },
 y_axis: {
   type: "single",
   filterByValue: false
 },
 …
}

Step: {
  x_axis: {
    type: "single",
    filterByValue: false
  },
  y_axis: {
    type: "single",
    filterByValue: false
  },
  …
}
```

#### Functions

```javascript
function handleParameters(data)
```
Fills the model list and moves to the parameters tab - called when the server returns selected experiment info.

```javascript
function fetchParametersAndGetGraph()
```
Collects all the graph parameters selected by the user, generates a json and sends to the server.

```javascript
function fetchParameters()
```
Gathers all the parameters from the parameters form and returns a json – used in ```fetchParametersAndGetGraph()```.

```javascript
function sendParametersToServer(data)
```
Sends the given parameters to the server json – used in ```fetchParametersAndGetGraph()```.

```javascript
function displayGraph(data)
```
Display the graph received from the server.

```javascript
function fillModelListImages(data)
```
Fills the model list with available models and images.

```javascript
function getPresetList()
```
Requests the preset list from the server - used to fill the "load" section.

```javascript
function fillPresetList(data)
```
Fills the preset list with the response from the server.

```javascript
generateGraphParameters(data, model)
```
Generates the required graph parameters-creates the required input fields based on the selected model function 

#### Helper Functions

```javascript
function isParametersFormValid()
```
Returns true if form is filled, and false otherwise

```javascript
function findInDatalist(id,value)
```
Finds a given value in a data list with the given id

```javascript
function resetDisplay()
```
Resets the display - hides loaders and error messages.

```javascript
function fixHeight()
```
Fixes the height of the graph display tab.


#### ```helper-generation-functions.js```
Contains some additional helper functions solely for generating HTML fields in javascript.
Such functions include the following (and a few more):
```javascript
function generateDatalist(id) {...}
function generateSelect(id,isMultiple) {...}
function generateButton(id,className,text) {...}
```

***

# Back End (python)
The backend is using [Flask](http://flask.pocoo.org/), a microframework for Python, as a simple server.
It is composed of three major files:

### ```Server.py```
The server itself, it contains all the server handlers

```python
@app.route("/",methods=["GET"])
def main_page():
```

Serves the main page

```python
@app.route("/listdir",methods=["POST"])
def list_dir():
```
Handles the file browser requests

```python
@app.route("getcolumns",methods=["POST"])
def list_cols():
```
Returns the columns in the currently selected project, and the current modules

```python
@app.route("getvals",methods=["POST"])
def get_values():
```
Returns the values of a data column

```python
@app.route("load",methods=["POST"])
def load_preset():
```
Returns to saved models that are applicable to the selected experiment

```python
@app.route("save",methods=["POST"])
def save_preset():
```
Handles saving of new models

```python
@app.route("delete",methods=["POST"])
def delete_preset():
```
Handles deleting of models

```python
@app.route("plot",methods=["POST"])
def plot():
```
Handles plotting by dynamically calling the appropriate plugin. It returns embeddable div and js objects

```python
def module_reloader():
```
Used by each thread to reload its plugin if the reload plugins UI button was pressed

```python
@app.route("/reloadplugin",methods=["GET", "POST"])
def reload_plugin():
```
Handles the UI reload plugins button

### ```Directory_listing.py```
This module contains the logic behind the file browser, the function ```get_subtree()``` which returns one layer of files/folders at a time for consumption by the "jsTree" front-end module

### ```Data_source.py```
This module contains the experiment to SQL parser class ```Datasource``` which automatically analyzes experiment files if required.

## Configuration file:
The file ```server_config.py``` is the configuration file for this server

Currently, the used keys are:

 - port: the port to start on (default 5000)
 - experiment_root_dir: the root folder to display in the file browser (default server)
 - debug: True/False will enable/disable a lot of extra prints to the console
 - SECRET_KEY: required for sessions (and thus the server) to work, set this to be a random long string

The rest of the used keys are documented in [Flask documentation](http://flask.pocoo.org/docs/0.12/config/).