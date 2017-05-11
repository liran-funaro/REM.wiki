The Graph Generation System was designed to provide an interface for graph generation based on experiment data, using a client-server web interface.

Using this system, the user can connect to a website, select a specific data file, graph model and parameters, and plot a graph in the browser.

The graphs are generated using the [Bokeh](http://bokeh.pydata.org/en/latest/) library in python and are interactive - allowing zoom pan and save operations.

The system also allows to save/load/delete presets plots for different data files, as well as an option to define your own plugin.

### Definitions
 - **Experiment file** – a file containing the experiment data
 - **Model** – a type of graph.  E.g. – line, heat map, step etc
 - **Input Parameters** – the input fields with the available options.  Defined per model. (e.g.  dropdown menu with all the machine names)
 - **Selected parameters** – the parameters selected by the user from the input parameter (e.g. "time_stamp")
 - **Preset** – contains a name, the graph model, and the selected parameters (e.g. line, time_stamp, performance)
 - **Graph** – a visual representation of the selected model and input parameters
 - **Plugin** – a python file which can be written by the user.  Contains a definition for a graph model and input parameters