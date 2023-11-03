# Effects

Effects are a class of objects that can perform modifications to a GameObject when applied and undo their modifications when removed. Effects are used with traits and social rules to make changes to characters and relationships.

## Using effects

Effects are specified within the `effects` section of traits. Each effect `type` is internally mapped to a class type of the same name that inherits from Neighborly's `Effect` base class. Within the key-value pair specification, all other key-value pairs aside from the `type` key are passed to a function that constructs a new instance of that effect type.

The example below shows a trait with multiple effects. All effects are applied when a trait is attached. One of the effects adds a new location preference rule that accepts a list of preconditions. Like effects, precondition specifications require the user to provide a `type: ...`, and all other key-value pairs are used to parameterize an instance of that precondition type. Here we specify that this location preference only applies to places that serve alcohol.

```json
{
  "drinks_too_much": {
    "display_name": "Drinks too much",
    "effects": [
      {
        "type": "StatBuff",
        "stat": "health_decay",
        "amount": 0.05,
        "modifier_type": "FLAT"
      },
      {
        "type": "AddLocationPreference",
        "preconditions": [
          {
            "type": "HasTrait",
            "trait": "serves_alcohol"
          }
        ],
        "amount": 0.2
      }
    ]
  }
}

```

## Built-in effects

Below are a list of all the currently built-in effect types. If users want to add more, they can create a new subclass of `Effect` and register their effect type using.

```python
sim.world.resource_manager.get_resource(EffectLibrary).add_effect_type(CustomEffect)
```

- **StatBuff**: Adds a modifier to a relationship's interaction_score stat
  - Parameters:
    - `stat`: the ID of the stat to buff
    - `modifier_type`: "FLAT", "PERCENT_ADD", or "PERCENT_MULTIPLY"
    - `amount`: number

- **IncreaseSkill**: Permanently increases a skill stat
  - Parameters:
    - `skill_name`: str
    - `amount`: number

- **AddLocationPreference**: Adds a location preference rule to the character
  - Parameters:
    - `preconditions`: list of preconditions
    - `modifier_type`: "Flat", "PercentAdd", or "PercentMult"
    - `amount`: number

- **AddSocialRule**: Adds a social rule to the character
  - Parameters:
    - `preconditions`: list of preconditions
    - `effects`: list of effects

## Defining new effects
