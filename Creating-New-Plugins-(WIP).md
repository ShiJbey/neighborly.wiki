Plugins are how Neighborly enables users to inject custom code into the simulation. They may be single python modules or entire packages. The only requirement is that when importing the plugin, there is a `setup` function available for the simulation to call.

Take a look at the code below. This is an example of a Neighborly plugin that is a single module. It creates a custom component and an associated factory. Finally, it adds the factory to the engine instance passed via the PluginContext object. In addition to adding new components, plugins may also add new systems and resources to the entity-component system.

```python
# custom_plugin.py

from neighborly.simulation import PluginContext
from neighborly.core.ecs import Component
from neighborly.core.engine import AbstractFactory

class CustomComponent(Component):
    ...

class CustomComponentFactory(AbstractFactory):
    ...

def setup(ctx: PluginContext) -> None:
    """Add plugin data to the simulation"""
    
    ctx.engine.add_component_factory(CustomComponentFactory)

   # other configuration
    ...
```

## Including the plugin in the configuration

There are two methods to import your new plugin. the easiest of the two is to supply the name of the module and the path to import it from relative to the current working directory.