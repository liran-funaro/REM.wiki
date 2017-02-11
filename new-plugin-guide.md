to add a new graph type plugin you need to create a .py file in server/GraphPlugins
the file must contain a class by the same name as the file i.e. steveGraph.py will contain the class steveGraph
the class requires 2 functions

`def getparameters(self):`
this function should define a dict (or preferably an ordered dict) that defines what value the web application will request form the user and the source and type of this date
here is an example, assuming the class name is steveGraph:
`params = OrderedDict()
 params['x_axis'] = {'type':'single','source':'cols'}
 params['y_axis'] = {'type':'single','source':'cols'}
 params['group_by'] ={'type':'single','source':'name'}
 return {'steveGraph':params}`
the valid parameters to 'type' are currently: single, multiple.
where single will ask the use to pick exactly one item and multiple will lets the user pick more than one

the valid parameters to 'source' are cols and name, where cols would be the column names as they where parsed form the experiment file and name is the machine name from the experiment metadata, such as vm-1, vm-2

the return value should be a dict containing a single key:value pair where the key is the class name and the value is the parameters dict as shown above.

the second function will be:
`def plot(self, filename, sqlpath, x_axis, y_axis, group_by):`
'filename' is the name of the experiment file we are working in, this is usually used for naming output files, such as CSV of teh data or the html of the graph
'sqlpath' is the path to the relevant sqlite database containing all the parsed experiment information
all the other parameters should be the same as the parameters in the 'getparameters' function described above

this function should create a bokeh graph using bokeh.charts or bokeh.plotting (never import from bokeh.charts or bokeh.plotting directly as you may get collisions! instead import charts and/or plotting from bokeh and use them by their long names i.e charts.<function>)
then run the generated graph through 'components' function from bokeh.embed which generates a div and js component
then it needs to save the js to a file and return a dict containing the div and the path to the js, such as:
`return {'div':div, 'js':js_path}`

the add an icon to the newly created plugin, drop a png with the class name into server/static/img/pluginImg/
