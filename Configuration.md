The file ```server/config.py``` is the configuration file for this server.
It should contain a variable named ```config```, holding a ```dict```.

```python
# config.py
config = dict(
    ...
)
```

### Configuration Keys
We have two kinds of configurations. The internal configurations, and flask configurations.

#### Internal Configuration
 - ```data_root_dir```: the root folder to display in the file browser (default server).
   If an environment variable with that name exists, it will be used instead.
 - ```plugins_path```: The path of the plugins folder (relative to the ```server``` folder).
 - ```internals_db```: The path of the internals database (relative to the ```server``` folder).
 - ```export_path```: The path of the folder to export files for each data file (relative to the data file).

#### Flask Configuration
 - ```port```: tThe port to start on (default 5000).
 - ```debug```: True/False will enable/disable a lot of extra prints to the console.
 - ```hostname```: The host name to use in the server.
 - ```SECRET_KEY```: Required for sessions (and thus the server) to work, set this to be a random long string

The rest of the used keys are documented in [Flask documentation](http://flask.pocoo.org/docs/0.12/config/).
