Neighborly uses YAML files for configuration. By default, the Neighborly CLI looks for a `neighborlyconfig.yaml` file in the current working directory. if it doesn't find one, then it will also look for `neighborlyconfig.yml` and `neighborlyconfig.json`. Users may also supply the `-c` or `--config` flags followed by the path to a configuration file.

Within configuration files, users can specify parameters for the simulation and information about any plugins that should be loaded. Below is a schema of a YAML configuration file:

```yaml
# neighborlyconfig.yaml
simulation:
  seed: <int> # Seed used for random-number generation
  hours_per_timestep: <int> # Hours to elapse during low resolution simulation
  start_date: <iso date string> # Starting date in the simulation
  end_date: <iso date string> # Ending date when establishing the setting for the town
  town:
    name: <Tracery rule string> # Tracery rule specifying how to generate town names 
    width: <int>
    length: <int>
plugins: # Accepts list of strings or objects
  - <string> # python module name as if using import statement
  - name: <string> # python module name as if using import statement
    path: <string> # Path for where to find the python module/package
```

## Handling Plugins

Plugins may be specified using either a name or an object containing the name and path. If the plugin was installed to the current python environment using pip, then use the name-only version. Neighborly will look for this package in its existing path and import it accordingly. If the plugin is a single python file or a package of multiple files, the config needs the full object specification. Please supply the name of the module/package as if using an import statement, and provide the path to the module/package relative to the configuration file. 

Instructions for creating a new plugin are on the [Create New Plugins](https://github.com/ShiJbey/neighborly/wiki/Creating-New-Plugins-(WIP)) page.

