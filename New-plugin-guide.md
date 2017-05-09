to add a new graph type plugin you need to create a .py file in server/GraphPlugins
the file must contain a class by the same name as the file i.e. steveGraph.py will contain the class steveGraph
the class requires 2 functions

`def getparameters(self):`
this function should define a dict (or preferably an ordered dict) that defines what value the web application will request form the user and the source and type of this date
here is an example, assuming the class name is steveGraph:

`params = OrderedDict()`   
`params['x_axis'] = {'type':'single', 'filterByValue':False}`  
`params['y_axis'] = {'type':'single', 'filterByValue':False}`  
`params['group_by'] ={'type':'multiple', 'filterByValue':True}`   
`return {'steveGraph':params}`   


Note1: that the class name doesn’t have to be the same as the file name, but the ‘name’ in the return line has to be the name of the class! in the UI you will see the name of the file  

Note2: while you can reload plugins on the fly you cannot change the name of the class on the fly (a server restart will be required)  
The valid parameters to 'type' are currently: single, multiple. Where single will ask the use to pick exactly one item and multiple will lets the user pick more than one  
The valid parameters for 'filterByValue' are True and False, where True would let you select a column name and then let you select values from that column and false would only let you select a column name  
The return value should be a dict containing a single key:value pair where the key is the class name and the value is the parameters dict as shown above.  
the second function will be: def plot(self, filename, sqlpath, x_axis, y_axis, group_by):'filename' is the name of the experiment file we are working in, this is usually used for naming output files, such as CSV of the data or the html of the graph 'sqlpath' is the path to the relevant sqlite database containing all the parsed experiment information all the other parameters should be the same as the parameters in the 'getparameters' function described above(in the same order!)
This function should create a bokeh graph using bokeh.charts or bokeh.plotting (never import from bokeh.charts or bokeh.plotting directly as you may get collisions! instead import charts and/or plotting from bokeh and use them by their long names i.e charts.) then run the generated graph through 'components' function from bokeh.embed which generates a div and js component. The function returns a dict containing the div and the js, such as:
`return {'div':div, 'js':js}`  
This function is also the place to define your exports, such as saving the generated graph as a standalone html, or exporting the values as JSONs, etc… please look at the provided plugins for a reference on this  

To add an icon to the newly created plugin, drop a png with the same file name into server/static/img/pluginImg/
