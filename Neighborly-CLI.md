## Overview

Neighborly provides a command-line interface (CLI) that runs the simulation and
accepts configuration files to customize its behavior. Users can start the CLI
by running `neighborly` or `python -m neighborly` in their command line. The CLI
runs a _Talk of the Town_ clone by default.
Users can customize the CLI's behavior by specifying command-line arguments or
using a configuration file. To view the complete list of command-line arguments,
please use `neighborly --help` or `python -m neighborly --help`.

## Neighborly's command-line arguments 

* **-h, --help**: show help message and exit
* **-v, --version**: Print the version of Neighborly
* **-c CONFIG, --config CONFIG**: Path to the `neighborlyconfig.yaml` file to load for
    configuration
* **-o OUTPUT, --output OUTPUT**: path to write final simulation state
* **-d, --debug**: Print verbose debug output and save a log file
* **--no-emit**: Disable creating an output file with the simulation's final state
* **-q,, --quiet**: Disable all printing to stdout

## Configuring Neighborly with a file

Neighborly uses YAML files for configuration. Below is a schema of a YAML configuration file. 
Within configuration files, users can specify parameters for the simulation and
information about any plugins that should be loaded. All parameters are optional and will 
be replaced with internal default values if not specified. By default, the Neighborly CLI looks for
a `neighborlyconfig.yaml` file in the current working directory. If it doesn't find
one, it will alternatively look for a `neighborlyconfig.yml` or `neighborlyconfig.json` file.
Users may supply the `-c` or `--config` flags followed by the path to a
configuration file to point the CLI to a different location.

```yaml
# Should the CLI restrict writing to the console
quiet: <yes or no>
# Seed used for random number generation
seed: <int | string>
# Hours to elapse each simulation tick
hours_per_timestep: <int>
# Starting date for world generation YYYY-MM-DD
world_gen_start: <date string> (
# Date world generation ends YYYY-MM-DD
world_gen_end: <date string> (Optional)
# The number of years to simulate if no world_gen_end date is provided
years_to_simulate: <int> (Optional)
# Size of the town
town_size: <small | medium | large> or [int, int]
# Name of the town
town_name: <string>
# Plugins to load before running
plugins: # Accepts a list of strings or objects
  - <string> # python module name as if using an import statement
  - name: <string> # python module name as if using an import statement
    path: <string> (optional) # Path for where to find the python module/package if local
    options: # Key-value pair options to pass to the plugin when setting up the simulation
       <key>: <value>
       ....
```

### Using Plugins

Plugins are at the heart of Neighborly's flexibility. Users don't need to touch any
Python code to use plugins in their simulations. Within their configuration file,
users can specify the module name for a plugin or a YAML map containing the
module name of the plugin and an optional path where the plugin can be found. The
path does not need to be specified if the plugin was installed using pip. If a path
is specified, Neighborly will look for the plugin on this path and attempt to import it.
The given path should either be an absolute file path or a path relative to the configuration 
file's location. Additionally, users may include an options field, which is
a key-value map of parameters to pass to the plugin when setting it up. Plugin authors 
should specify documentation on what parameters are available for each plugin.



