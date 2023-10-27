# Skill System

Neighborly's skill system is fairly basic in that, for each character, we map skill definitions to stats that track how proficient the character is at that skill. For example, skills can be things like cooking, swordsmanship, marksmanship, water magic, explosion magic, flirting, etc. All skills are measured on an interval from 0 to 255.

Characters can be given skills when they are generated, and they can acquire skills from working different jobs. Skills are mainly used as a precondition for characters qualifying for certain job roles at businesses within the settlement. The [[Job Role|Job Roles]] wiki page explains how to perform skill checks as preconditions for job roles. Skills may also be used as considerations or buffs when calculating the probability of success when performing a behavior in a system.

## Specifying skill types

Users specify new skills in YAML files. Below are examples of a few skills. Each definition starts with a definition ID that is unique to this skill. Each definition has two optional attributes, the `display_name` and `description`. The display name is a regular English name given to the skill. Unlike the definition IDs, display names do not need to be unique. While it may be confusing, multiple skill definitions can have the same display name. The description is a short text blurb about what the skill represents. They help when generating prose descriptions of characters and their skills.

```yaml
# An example of specifying skills in YAML
cooking:
  display_name: Cooking
  description: A measure of how good a character is at cooking delicious food.

swordsmanship:
  display_name: Swordsmanship
  description: A measure of how well a character can handle a sword.

explosion_magic:
  display_name: Explosion Magic
  description: A measure of how proficient a character is at using explosion magic.
```

## Using skills from Python

Skills are tracked in `Skills` components attached to characters. Most of the time, if you're writing Python code to modify skills, you will not want to modify this component directly. Instead, you will want to interface with them using the provided helper function(s) in the `Neighborly.helpers.skills` module. Below is an example of checking and modifying skills. Internally, all characters are given entries for all authored skills. This simplifies skill checks and data analysis at the cost of memory space.

```python
from neighborly.simulation import Simulation
from neighborly.loaders import load_characters, load_skills
from neighborly.helpers.character import create_character
from neighborly.helpers.skills import get_skill
from neighborly.components.stats import StatModifier, StatModifierType


sim = Simulation()

# Load authored data for generating characters and skills
load_characters("path/to/file.yaml")
load_skills("path/to/file.yaml")

# Instantiate the simulation to process loaded skill definitions
sim.instantiate()

# Create a new character
character = create_character(sim.world, "person")

# Get a character's skill
cooking_skill = get_skill(character, "cooking")

# Change the base value
cooking_skill.base_value += 1

# Add stat modifiers
cooking_skill.add_modifier(
    StatModifier(
        modifier_type=StatModifierType.Flat,
        value=25,
    )
)

# Print the final calculated value
print(cooking_skill.value)
#    26
```
