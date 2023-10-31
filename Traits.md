# Traits

Traits are tags that can be applied to entities like characters, relationships, and businesses. Traits can represent personality types, faction memberships, and relationship types/statuses ("coworker", "dating", "secret-lover", ...). Their greatest strength is that users can specify effects that are triggered when the trait is added to a GameObject. Effects can range from stat/skill buffs to location preferences to social rules. When a trait is added to an object, all the effects are immediately applied. And when a trait is removed, all the effects are also undone. For example, say we have a `friendly` trait that boosts a character's `sociability` stat and provides a `reputation` boost on all relationships. When the trait is added, that character will immediately get the stat buff and a boost on all their active relationships. And when the trait is removed, they will also lose their `sociability` boost, and all relationships will lose the `reputation` boost.

If you are interested in learning how to create custom effect types and make them available for content authoring, please see the [[Effects page|Effects]].

## Defining new traits

Users should define all traits within a JSON file(s). All traits can be specified within the same file. Please remember that if you specify a spawn_frequency, characters may spawn with that trait. If the trait is not meant for characters, this may result in runtime issues. Trait definitions have the following optional fields:

- `display_name`: A one to two-word name for displaying in text. (default is the trait ID)
- `description`: A short text description of the trait. (default is "")
- `effects`: A list of effect objects data. (default is [])
- `conflicts_with`: A list of IDs of traits this trait cannot coexist with on the same object. (default is [])
- `spawn_frequency`: (For character traits) The relative frequency of a character being gaining the trait when generated. (default is 0)
- `inheritance_chance_single`: The probability of a character inheriting this trait if one parent has it. (default is 0)
- `inheritance_chance_both`: The probability of a character inheriting this trait if both parents have it. (default is 0)

Below is an example of a `Gullible` trait. As with other definition types, we start with a unique trait ID followed by a colon. All attributes for the trait are then specified below it. Notice that it has two effects specified for when this trait is added. Each effect starts with a `type` key that specifies the effect type, followed by additional key-value pair parameters to use when constructing the effect object. Here we have a sociability buff and a social rule. There are buff effects for all character and relationship stats. The `AddSocialRule` effect is special because it is how traits change a character's feelings toward other characters. Here we have a social rule that boosts the gullible character's outgoing reputation scores. See the [[Social Rules|Social Rules]] page for more information about social rules.

```yaml
{
    "gullible": {
        "display_name": "Gullible",
        "description": "This character is more trusting of others to a fault.",
        "effects": [
            {
                "type": "StatBuff",
                "stat": "sociability",
                "amount": 3
            },
            {
                "type": "AddSocialRule",
                "effects": [
                    {
                        "type": "StatBuff",
                        "stat": "reputation",
                        "amount": 5
                    }
                ]
            }
        ],
        "conflicts_with": [ "skeptical" ],
        "spawn_frequency": 1,
        "inheritance_chance_single": 0.25,
        "inheritance_chance_both": 0.5
    }
}
```

## Loading traits into the simulation

Neighborly supplies users with loaders for various types of data. JSON files should contain all of one type of data. In this case, trait files should only contain trait definitions. Users can load their trait definitions into the simulation using the following function

```python
from neighborly.simulation import Simulation
from neighborly.loaders import load_traits

sim = Simulation()

load_traits(sim, "path/to/file")`
```

## How do characters get traits?

All traits that have a spawn_frequency greater than zero are considered for selection when generating a new character. The default is to select a max of 3 eligible traits. This all happens within a call to `create_character(world, "definition_id")`. If you want to change the max number of spawned traits, add the `n_traits` keyword argument to the `create_character` function call. The following code would create a new character using the "aristocrat" definition with a maximum of 8 traits.

```python
create_character(sim.world, "aristocrat", n_traits=8)
```

## Using traits from python

Neighborly has a few helper functions to help users interface with traits from Python -- `add_tait`, `has_trait`, and `remove_trait`. The helper functions are located in the `neighborly.helpers.traits` module. Users should use these functions instead of interfacing directly with the `Traits` component that is attached to all characters, relationships, and businesses. Each function accepts the GameObject to modify and the definition ID of the trait.

```python
from neighborly.simulation import Simulation
from neighborly.helpers.traits import add_trait, has_trait, remove_trait
from neighborly.loaders import load_traits, load_characters

sim = Simulation()

load_traits(sim, "path/to/file.json")
load_characters(sim, "path/to/characters.json")

# Traits are initialized at the start of the simulation
sim.initialize()

character = create_character(sim.world, "farmer")

add_trait(character, "flirtatious")

assert has_trait(character, "flirtatious") is True

remove_trait(character, "flirtatious")

assert has_trait(character, "flirtatious") is False
```
