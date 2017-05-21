To add a new graph type plugin you need to create a ```.py``` file in the ```server/plugins``` folder.
The file must contain the following (required) 4 functions (module functions):

```python
def description():
```
Returns a representive string which will be displayed to the user.


```python
def image_path():
```
Return a string path to an represeting image. The image should be in the `'static'` folder of the server.

```python
def parameters():
```
This function should define a ```dict``` (or preferably an ```OrderedDict```) that defines the value that the web application will request form the user, its source and its type.

Here is an example, assuming the class name is steveGraph:

```python
def parameters():
    params = OrderedDict()
    params['x_axis'] = {'type':'single', 'filterByValue': False} 
    params['y_axis'] = {'type':'single', 'filterByValue': False} 
    params['group_by'] = {'type':'multiple', 'filterByValue': True}
    return params
```

The valid parameters for "type" are currently: "single" or "multiple".
 
 - "single" will ask the user to pick exactly one item
 - "multiple" will let the user pick more than one item

The valid parameters for "filterByValue" are ```True``` and ```False```.

 - ```True``` would let the user select a column name and then let the user select values from that column
 - ```False``` would only let the user elect a column name

The return value should be a ```dict``` containing key/value pairs, as shown above.  

```python
def plot(data_source, **parameters):
```

 - "data_source" is an `DataSource` object that allows accessing the data.
 - "parameters" should be the same as the parameters in the `parameters()` function described above (in the same order!)

This function should create a bokeh graph using ```bokeh.charts``` or ```bokeh.plotting```.

The function returns a ```tuple``` containing the div and the js, such as:

```python
return js_data, div_data
```

This function is also the place to define your exports, such as saving the generated graph as a standalone HTML, or exporting the values as JSONs.

**Note**: never import from ```bokeh.charts``` or ```bokeh.plotting``` directly as you this will generate collisions! Instead import ```charts``` and/or ```plotting``` from ```bokeh``` and use them by their long names (i.e ```charts.WHATEVER```) then run the generated graph through the ```components()``` function from ```bokeh.embed``` which generates a div and js component.

***

It is recommended to look at the provided plugins for a good reference and a working example.