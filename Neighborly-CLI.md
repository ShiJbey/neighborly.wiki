Neighborly provides a commandline interface (CLI) that runs the simulation and
accepts configuration files to customize its behavior.

After installing the package via pip, users can run
`python -m neighborly` to execute the CLI. To see more information
about the arguments to the CLI, use `python -m neighborly --help`.

Here are the arguments accepted by the CLI:

* **-h, --help**: show help message and exit
* **-v, --version**: Print the version of Neighborly
* **-c CONFIG, --config CONFIG**: Path to the neighborlyconfig.yaml file to load for
    configuration
* **-o OUTPUT, --output OUTPUT**: path to write final simulation state
* **-d, --debug**: Print verbose debug output and save a log file
* **--no-emit**: Disable creating an output file with the simulation's final state
* **-q,, --quiet**: Disable all printing to stdout

## Neighborlyconfig.yaml

Neighborly uses YAML files for configuration. By default, the Neighborly CLI looks for
a `neighborlyconfig.yaml` file in the current working directory. If it doesn't find
one, then it will also look for `neighborlyconfig.yml` and `neighborlyconfig.json`.
Users may also supply the `-c` or `--config` flags followed by the path to a
configuration file.

Within configuration files, users can specify parameters for the simulation and
information about any plugins that should be loaded.

Below is a schema of a YAML configuration file. All parameters are optional:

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

## Handling Plugins

Plugins may be specified using either a name or an object containing the name and path.
If the plugin was installed to the current python environment using pip, then use the
name-only version. Neighborly will look for this package in its existing path and
import it accordingly. If the plugin is a single python file or a package of multiple
files, the config needs the full object specification. Please supply the name of the
module/package as if using an import statement, and provide the path to the
module/package relative to the configuration file.

Instructions for creating a new plugin are on the
[Create New Plugins](https://github.com/ShiJbey/neighborly/wiki/Creating-New-Plugins-(WIP))
page.
