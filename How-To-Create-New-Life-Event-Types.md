This how-to explains the way that I have created new LifeEventTypes
and added them to the simulation.

# What are LifeEventTypes

**LifeEventTypes** are how characters express behavior, interact,
and react to their world. They are constructed with a name, 
probability of running, set of roles, and an execution/effect function.

# Step 1: Create a factory function

The first step is creating a factory function that will return an instance of
your custom life event. For clarity, we use the following naming convention.
`<custom_event_name>_event_type` in all lowercase, separated by underscores.
Within this function, we will define nested functions to handle casting
characters into roles and executing the event. I found that this encapsulates 
everything nicely while leaving you the ability to customize behavior.

Take a look at the code below. We define a custom event type called `win_lottery_event_type`.
When this event activates, the chosen character will become a millionaire.

```python
def custom_event_type(probability: float) -> LifeEventType
    """Character experiences custom life event"""

    def bind_character(world: World, event: LifeEvent) -> Optional[GameObject]:
        """Choose random adult"""
        candidates: List[GameObject] = []
        for gid, adult in world.get_components(Adult):
                candidates.append(adult.gameobject)

        if candidates:
            return world.get_resource(NeighborlyEngine).rng.choice(candidates)

    def execute(world: World, event: LifeEvent) -> EventResult:
        character = world.get_gameobject(event["Character"])
        new_assassin.add_component(Assassin())
        return EventResult(generated_events=[event])

    return LifeEventType(
        name="BecomeAssassin",
        probability=probability,
        execute_fn=execute,
        roles=[EventRoleType(name="Character", binder_fn=bind_character)],
    )
```

## Step 2: Create a Millionaire Component

The above code will give an error because we have not defined a `Millionaire`
component. We will do this now. The code below creates a new Status component
class.

```
from neighborly.core.status import Status

class Millionaire(Status):

    def __init__(self) -> None:
        super().__init__("Millionaire", "This character is rich")

```