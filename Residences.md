# Residences

```python
house = ResidenceDef(
    name="House",
    residential_units=1,
    spawn_frequency=3,
)

small_apartment_building = ResidenceDef(
    name="Small Apartment Building",
    residential_units=4,
    spawn_frequency=1,
)

medium_apartment_building = ResidenceDef(
    name="Medium Apartment Building"
    residential_units=6,
    spawn_frequency=1,
)

large_apartment_building = ResidenceDef(
    name="Large Apartment Building",
    residential_units=10,
    spawn_frequency=1,
)

class ResidenceDef
    """Configuration information for constructing new residence GameObjects."""

    def __init__(
        
    ) -> None:

    def initialize(gameobject: GameObject) -> None:
        """Initializes the components for the given residence GameObject.
        
        Parameters
        ----------
        gameobject
            The entity to initialize
        """
        raise NotImplemented()


def create_residence(world: World, residence_def: ResidenceDef) -> GameObject:
    """Create a new residence"""

    residence = world.gameobject_manager.spawn_gameobject()

    # Residence definition takes care of initializing all the components
    # associated with the residence
    residence_def.initialize(residence)
    
    ResidenceCreatedEvent(
        world=world,
        timestamp=world.resource_manager.get_resource(SimDateTime)
        residence=residence
    ).dispatch()

    return residence
```
