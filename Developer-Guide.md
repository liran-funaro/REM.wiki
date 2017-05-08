# REM- Reasonable Experiments Manager: Developer Guide

# General Description:

The Graph Generation System was designed to provide an interface for graph generation based on experiment data, using a client-server web interface.

The user can connect to a website, select a specific experiment,  select a graph model and parameters, and display a graph.

The graphs are generated using the Bokeh library in python and are interactive- allowing zoom pan and save operations.

The system also allows to save/load/delete presets per experiment file, as well as an option to define your own plugin.

### Definitions:

**Experiment file** – a file containing the experiment data

**Model** – a type of graph.  E.g. – line, heat map, step etc

**Input Parameters** – the input fields with the available options.  Defined per model. (e.g.  dropdown menu with all the machine names)

**Selected parameters** – the parameters selected by the user from the input parameter (e.g. &#39;time\_stamp&#39;)

**Preset** – contains a name, the graph model, and the selected parameters (e.g. myline: line, time\_stamp , performance, name:vm-1)

**Graph** – a visual representation of the selected model and input parameters

**Plugin** – a python file which can be written by the user.  Contains a definition for a graph model and input parameters

# Front End:

## File Explorer:

All file explorer functions are located in **file-explorer.js**

The explorer is created using the jstree library.
It works by first contacting the server for the initial creation- this provides the root directory and the files and folders that are in it.
Then upon user selection, if the user double-clicked on a folder an update request is sent to the server and the tree&#39;s data is updated with the new directory&#39;s information.
In order to support &#39;1 up&#39; functionality, the directory&#39;s path is saved as a global variable.

#### Functions:

//draws the initial tree with the data received from the server - called once
**function drawTree(data)**

//updates the tree with new data
**function updateTree(data)**

//makes a request to the server to get the tree information with the given url
//if the request was successful, the success function is then called
**function callListdir(url,successFunction)**

//checks that the selected id is indeed a file-type
**function isValid(node)**

//sends the selected experiment path to the server to get the experiment parameters
//upon success, moves to handleParameters() which generates the corresponding UI
**function sendExperimentToServer()**

Global variables:
var currDir;                //holds the current directory



## Parameter Selection:

All the parameter generation and graph display functions are located in **parameter-handling.js**

The experiment parameters that were received from the server are used to generate the input UI elements dynamically.

The response from the server appears in the following format:

1. cols:[&quot;arguments&quot;, &quot;arguments-description&quot;, &quot;avg&quot;, &quot;cache-auction-round&quot;, &quot;cache-auction-time&quot;, &quot;cache-bid&quot;,…]
2. models:{,…}
  1. Boxplot:{x\_axis: {type: &quot;single&quot;, filterByValue: false}, y\_axis: {type: &quot;single&quot;, filterByValue: false},…}
  2. Heat:{x\_axis: {type: &quot;single&quot;, filterByValue: false}, y\_axis: {type: &quot;single&quot;, filterByValue: false},…}
  3. Line:{x\_axis: {type: &quot;single&quot;, filterByValue: false}, y\_axis: {type: &quot;single&quot;, filterByValue: false},…}
    1. group\_by:{type: &quot;multiple&quot;, filterByValue: true}
    2. x\_axis:{type: &quot;single&quot;, filterByValue: false}
    3. y\_axis:{type: &quot;single&quot;, filterByValue: false}
  4. Step:{x\_axis: {type: &quot;single&quot;, filterByValue: false}, y\_axis: {type: &quot;single&quot;, filterByValue: false},…}

**Cols** : Contains all the column names from the experiment file.

**models:** a dictionary of the available models-
the key is the model name, and the value is the model input parameters.
This is a nested dictionary, to explain we can use &#39;Line&#39; as an example:

Line is the key, and the name of the model.
It&#39;s value is a dictionary,  each key is a field. For example-
 x\_axis –which has &#39;filterByValue&#39; = false
This indicates that the field will not allow an option to select a specific value (for example,  time\_stamp,  you will not be able to select a specific timestamp like 1,2,3 etc).

 group\_by has &#39;filterByValue&#39; = true
so upon selection, a second field will be created and displayed, containing the values of the selected column.

When filterByValue = true, the type of field to be created will appear under &#39;type&#39;.
&#39;single&#39; will display a single selection dropdown menu.
&#39;multiple&#39; will display a list where multiple values can be chosen.

#### Functions:

//fills the model list and moves to the parameters tab - called when server returns selected experiment info
**function handleParameters(data)**

//collects all the graph parameters selected by the user,
//generates a json and sends to the server
**function fetchParametersAndGetGraph()**

//gathers all the parameters from the parameters form and returns a json – used in &#39;fetchParametersAndGetGraph&#39;
**function fetchParameters()**

//sends the given parameters to the server json – used in &#39;fetchParametersAndGetGraph&#39;
**function sendParametersToServer(data)**

//display the graph received from the server
**function displayGraph(data)**

//fills the model list with available models and images
**function fillModelListImages(data)**

//requests the preset list from the server - used to fill the &#39;load&#39; section
**function getPresetList()**

//fills the preset list with the response from the server
**function fillPresetList(data)**

//generates the required graph parameters
//-creates the required input fields based on the selected model function **generateGraphParameters(data, model)**

The file also contains some helper functions:

//returns true if form is filled, and false otherwise
**function isParametersFormValid()**

//finds a given value in a datalist with the given id
**function findInDatalist(id,value)**

//resets the display - hides loaders and error messages
**function resetDisplay()**

//fixes the height of the graph display tab
**function fixHeight()**

helper-generation-functions.js  contains some additional helper functions solely for generating html fields in javascript.

Such functions include-

**function generateDatalist(id)
function generateSelect(id,isMultiple)
function generateButton(id,className,text)**      etc.

## Client-Server communication:

| **Explanation** | **Response** | **Parameters** | **Request** |
| --- | --- | --- | --- |
| Client creates the file explorer tree from the response.Used when loading the page or when updating the file explorer upon user selection.
  | A dictionary with 2 keys- json: which is used to generate the file explorer tree, and url: which provides the root directory url.e.g:
{json:[,…]url:&quot; /media/pie/GIT/REM/server/experiments/&quot;}  | String with the requested path or empty []. e.g.&quot;/media/pie/GIT/REM/server/experiments/exp1&quot; | listdir |
| Used when user clicks &#39;ok&#39; on an experiment file, initiating the parameter generation

    | A dictionary with the column (cols) and the models of the specific experiment.e.g.:{
cols:[&quot;arguments&quot;, &quot;arguments-description&quot;, &quot;avg&quot;, &quot;cache-auction-round&quot;, &quot;cache-auction-time&quot;, &quot;cache-bid&quot;,…]models:{,…}Line:{x\_axis: {type: &quot;single&quot;, filterByValue: false}, y\_axis: {type: &quot;single&quot;, filterByValue: false},…}
}  | String with the requested path (id of the selected node) or empty []. e.g.&quot;/media/pie/GIT/REM/server/experiments/exp1&quot; | getcolumns |
| When a field is marked as &#39;filterByValue = true&#39; we would like to filter by a specific value, and not by the column name.When a user selects a column, we query the server for the values of that column. | A dictionary with all the values of the requested column (parameters) and the axis name (key) e.g.:
{&quot;parameters&quot;: [&quot;Host&quot;, &quot;vm-1&quot;, &quot;vm-2&quot;], &quot;key&quot;: &quot;group\_by&quot;} | A dictionary with the name of the axis and the selected column name. e.g.:{&quot;key&quot;:&quot;group\_by&quot;,&quot;parameters&quot;:&quot;name&quot;} | getvals |
| When user finishes selecting the parameters and clicks ok to display the graph, OR, when a preset is selected. | Dictionary containing the div to insert in the html, and the corresponding js to run (as a string).e.g:{div:&quot;↵&lt;div class=&quot;bk-root&quot;&gt;↵    &lt;div class=&quot;bk-plotdiv&quot; id=&quot;40157552-5d48-4bfa-969e-1f398d7750ef&quot;&gt;&lt;/div&gt;↵&lt;/div&gt;&quot;js:&quot;(function() {↵  var fn = function() {↵    Bokeh.safely(function() {↵      var d..&quot;}  | Dictionary with the required parameters to plot e.g:{&quot;Line&quot;:{&quot;y\_axis&quot;:&quot;performance&quot;,&quot;x\_axis&quot;:&quot;timestamp&quot;,&quot;group\_by&quot;:{&quot;name&quot;:[&quot;vm-1&quot;,&quot;vm-2&quot;]}}} | plot |
| Used when the &#39;save&#39; button is pressed.   | &quot;preset saved&quot; or server error | Dictionary containing the provided name, and the preset detailsname:&quot;line&quot;preset: Line: {x\_axis: &quot;timestamp&quot;, y\_axis: &quot;performance&quot;, group\_by: {name: [&quot;vm-1&quot;, &quot;vm-2&quot;]}}}Name | save |
| Used when selecting an experiment, reload preset button clicked, or when changes occur to the preset list (save/delete) | A dictionary where the key is the given name of the preset, and the value is the paramteres.My\_preset:{Line: {y\_axis: &quot;performance&quot;, x\_axis: &quot;timestamp&quot;, group\_by: {name: [&quot;vm-1&quot;, &quot;vm-2&quot;]}}} | [] – no parameters | load |
| Used when the &#39;delete&#39; button is pressed on the preset tab. | &quot;preset deleted&quot; or server error | List of strings- names of the selected presets
[&quot;my\_preset&quot;,&quot;other\_preset] | delete |







# Back End:

The backend is made out 3 major files:

### Server.py

 The server itself, it contains all the server handlers

 **@app.route(&#39;/&#39;,methods=[&#39;GET&#39;])**

**def main\_page()**

 serves the main page

**@app.route(&#39;/listdir&#39;,methods=[&#39;POST&#39;])**

**def list\_dir()**

 handles the file browser requests

**@app.route(&#39;/getcolumns&#39;,methods=[&#39;POST&#39;])**

**def list\_cols()**

 returns the columns in the currently selected project, and the current modules

**@app.route(&#39;/getvals&#39;,methods=[&#39;POST&#39;])**

**def get\_values()**

 returns the values of a data column

**@app.route(&#39;/load&#39;,methods=[&#39;POST&#39;])**

**def load\_preset()**

 returns to saved models that are applicable to  the selected experiment

**@app.route(&#39;/save&#39;,methods=[&#39;POST&#39;])**

**def save\_preset()**

 handles saving of new models

**@app.route(&#39;/delete&#39;,methods=[&#39;POST&#39;])**

**def delete\_preset()**

 handles deleting of models

**@app.route(&#39;/plot&#39;,methods=[&#39;POST&#39;])**

**def plot()**

handles plotting by dynamically calling the appropriate plugin. It returns embeddable div and js objects

**def module\_reloader()**

 used by each thread to reload its plugin if the reload plugins UI button was pressed

**@app.route(&#39;/reloadplugin&#39;,methods=[&#39;GET&#39;, &#39;POST&#39;])**

**def reload\_plugin()**

 handles the UI reload plugins button

### Directory\_listing.py

 It contains the logic behind the file browser, the function &#39;get\_subtree&#39; which returns one layer of files/folders at a time for consumption by the `jstree` front-end module

### Data\_source.py

 It contains the experiment to sql parser class &#39;Datasource&#39; which automatically analyzes experiment files if required



## How to add a new plugin

To add a new graph type plugin you need to create a .py file in server/GraphPlugins the files should contain a class by the same name as the file i.e. steveGraph.py should contain the class steveGraph the class requires 2 functions

def getparameters(self): this function should define a dict (or preferably an ordered dict) that defines what value the web application will request form the user and the source and type of this date here is an example, assuming the class name is steveGraph: params = OrderedDict()
params[&#39;x\_axis&#39;] = {&#39;type&#39;:&#39;single&#39;, &#39;filterByValue&#39;:False}
params[&#39;y\_axis&#39;] = {&#39;type&#39;:&#39;single&#39;, &#39;filterByValue&#39;:False}
params[&#39;group\_by&#39;] ={&#39;type&#39;:&#39;multiple&#39;, &#39;filterByValue&#39;:True}
return {&#39;steveGraph&#39;:params}

Note: that the class name doesn&#39;t have to be the same as the file name, but the &#39;name&#39; in the return line has to be the name of the class!
note: while you can reload plugins on the fly you cannot change the name of the class on the fly (a server restart will be required)

The valid parameters to &#39;type&#39; are currently: single, multiple. Where single will ask the use to pick exactly one item and multiple will lets the user pick more than one

The valid parameters for &#39;filterByValue&#39; are True and False, where True would let you select a column name and then let you select values from that column and false would only let you select a column name

The return value should be a dict containing a single key:value pair where the key is the class name and the value is the parameters dict as shown above.

the second function will be: def plot(self, filename, sqlpath, x\_axis, y\_axis, group\_by):&#39;filename&#39; is the name of the experiment file we are working in, this is usually used for naming output files, such as CSV of the data or the html of the graph &#39;sqlpath&#39; is the path to the relevant sqlite database containing all the parsed experiment information all the other parameters should be the same as the parameters in the &#39;getparameters&#39; function described above(in the same order!)

This function should create a bokeh graph using bokeh.charts or bokeh.plotting (never import from bokeh.charts or bokeh.plotting directly as you may get collisions! instead import charts and/or plotting from bokeh and use them by their long names i.e charts.) then run the generated graph through &#39;components&#39; function from bokeh.embed which generates a div and js component. The function returns a dict containing the div and the js, such as:
return {&#39;div&#39;:div, &#39;js&#39;:js}

This function is also the place to define your exports, such as saving the generated graph as a standalone html, or exporting the values as JSONs, etc… please look at the provided plugins for a reference on this

To add an icon to the newly created plugin, drop a png with the class name into server/static/img/pluginImg/

## Configuration file:

The file server/config.py is the configuration file for this server

Currently the used keys are port: the port to start on (default 5000)
experiment\_root\_dir: the root folder you want displayed in the file browser (default server)
debug: True/False will enable/disable a lot of extra prints to the console
SECRET\_KEY: required for sessions (and thus the server) to work, set this to be a random long string

The rest of the used keys are documented here: [http://flask.pocoo.org/docs/0.12/config/](http://flask.pocoo.org/docs/0.12/config/)