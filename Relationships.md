# Relationships

Relationships track how characters and groups feel about each other. Relationships have five core stats. Relationships are directed.  So they describe the feelings of the relationship *owner* to a *target*.

1. `Romance`: A measure of the owner's romantic affinity toward the target.
2. `Reputation`: A measure of the owner's general (or platonic) affinity toward the target.
3. `RomanticCompatibility`: A measure of how strongly romantic feelings will passively grow or decrease over time.
4. `PlatonicCompatibility`: A measure of how strongly the reputation state will passively grow or decrease over time.
5. `InteractionScore`: A measure of how often characters interact during a year. This affects the strength of the passive growth/decline of the romance and reputation stats.

## Social Rules

Social rules modify how characters feel about each other. They help to make a more socially interesting simulation. Social rules are mostly associated with traits and can be added using the `AddSocialRule` Effect. For example, you can have a `prejudice-against-elves` trait that, when attached to a character, would add a social rule that decreases the base reputation of that character toward all characters with the 'elf' trait. Social rules allow us to build very complicated relationships between characters using constructs that are quite simple to create and modify.

Adding a social rule to a character will affect pre-existing and future relationships. When a social rule is removed, all relationships are recalculated.

### The structure of a social rule

Social rules have three pieces: _preconditions_, _effects_, and a _source_. The preconditions are callable objects or functions that accept a relationship GameObject as a parameter and return True if the relationship meets their conditions. The effects are Effect objects applied to the relationship if all the preconditions pass. These Effects have the same structure as those associated with traits, except they are provided a relationship as the target object to modify. Finally, the source tracks what was responsible for constructing the social rule and adding it to the character's `SocialRules` component. We use the source reference to track which social rules are associated with which traits.

### Defining social rules

Currently, all social rules are authored within traits using the `AddSocialRule` effect. Perhaps a later feature could be authoring global social rules that are applied to all characters regardless of their associated traits. Below is an example definition of our elf prejudice trait. With this trait attached, all relationships this character has with character with the `elf` trait will receive an automatic reputation penalty of -10.

```json
{
    "prejudice_against_elves": {
        "display_name": "Prejudice against elves",
        "description": "This character does not like elves",
        "effects": [
            {
                "type": "AddSocialRule",
                "preconditions": [
                    {
                        "type": "HasTrait",
                        "trait": "elf"
                    }
                ],
                "effects": [
                    {
                        "type": "StatBuff",
                        "stat": "reputation",
                        "amount": -10
                    }
                ]
            }
        ]
    }
}
```
