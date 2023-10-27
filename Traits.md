# Traits

Traits are tags that can be applied to entities like characters, relationships, and businesses. They started as a way to model character personalities. However, their use was expanded to apply to essentially any GameObject in the simulation. Traits could represent personality types, faction memberships, and relationship types/statuses ("coworker", "dating", "secret-lover", ...). Their greatest strength is that users can specify effects that are triggered when the trait is added to a GameObject. Effects can be anything ranging from stat/skill buffs to location preference and social rules. Also, these effects can be reversed when a trait is removed from a character. You can learn more about effects on the [[Effects page|Effects]].

## Defining new traits

Trait definitions have the following optional fields:

- `display_name`: A one to two-word name for displaying in text.
- `description`: A short text description of the trait.
- `effects`: A list of effect objects data.
- `conflicts_with`: A list of trait IDs of traits this trait cannot be added with.
- `spawn_frequency`: (For character traits) The relative frequency of a character being generated with the trait.
- `inheritance_chance_single`: The probability of a character inheriting this trait if one parent has it.
- `inheritance_chance_both`: The probability of a character inheriting this trait if both parents have it.

All traits can be specified within the same file. Please remember that if you specify a spawn_frequency, characters may spawn with that trait. If the trait is not meant for characters, this may result in runtime issues.

Below is an example of a `Gullible` trait. As with other definition types, we start with a unique trait ID followed by a colon. All attributes for the trait are then specified below it. Notice that it has two effects specified for when this trait is added. Each effect starts with a `type` key that specifies the effect type, followed by additional key-value pair parameters to use when constructing the effect object. Here we have a sociability buff and a social rule. There are buff effects for all character and relationship stats. The `AddSocialRule` effect is special because it is how traits change a character's feelings toward other characters. Here we have a social rule that boosts the gullible character's outgoing reputation scores. See the [[Social Rules|Social Rules]] page for more information about social rules.

```yaml
gullible:
  display_name: Gullible
  description: This character is more trusting of others to a fault.
  effects:
    - type: SociabilityBuff
      amount: 3
      modifier_type: Flat
    - type: AddSocialRule
      effects:
        - type: ReputationBuff
          amount: 5
          modifier_type: Flat
  conflicts_with:
    - skeptical
  spawn_frequency: 1
  inheritance_chance_single: 0.25
  inheritance_chance_both: 0.5

# This is an example of an empty trait. The curly brackets are used to tell YAML
# that there is supposed to be a collection of key-value pairs, but none have
# been specified yet. This method is often used to create placeholder traits that
# satisfy runtime systems but don't apply any side effects.
empty_trait: {}
```

## Loading traits into the simulation

Neighborly supplies users with loaders for various types of data. YAML files should contain all of one type of data. In this case, trait files should only contain trait definitions. Users can load their trait definitions into the simulation using the following function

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

load_traits(sim, "path/to/file.yaml")
load_characters(sim, "path/to/characters.yaml")

# Traits are initialized at the start of the simulation
sim.initialize()

character = create_character(sim.world, "farmer")

add_trait(character, "flirtatious")

assert has_trait(character, "flirtatious") is True

remove_trait(character, "flirtatious")

assert has_trait(character, "flirtatious") is False
```
