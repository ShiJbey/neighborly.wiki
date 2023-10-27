## Character Behavior

Character behavior is executed two ways.

The first and primary way is life events. Life events are triggered when
there are characters or other GameObjects that fit the specifications
for the roles defined by the event. You can think of Roles like roles in
a theatrical performance. GameObjects are cast into these roles if they
meet the requirements of the role.

When all roles are successfully casted, the event may trigger some additional
code to run that makes changes to the state of the simulation. This code

When an event fires, the simulation makes a record of it and the GameObjects
casted into the roles. We can use this information later for story sifting or
debugging.

## What is the difference between behaviors and events?

Events immediately create a new event that is recorded in the
simulation's history. They assume that when all the roles have
been casted, there are no additional checks that could veto the
event or directly trigger cascading events.

Behaviors are an abstraction built on behavior trees. Like events,
they cast an initial set of characters before executing the tree
logic. These characters are stored in a roles array within the
behavior tree's blackboard. Each leaf node in the tree
receives the current blackboard and world instances an parameters.
Nodes are responsible for performing checks and executing **Actions**.

**Reserved Blackboard Keys**

* "roles" - List of roles cast before and during execution
* "trigger" - Previous BehaviorTree/Action that triggered this (optional)
* "" -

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
