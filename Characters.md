# Characters

Characters inhabit the settlement, own business, interact, and generate events that we will later mine for emergent stories. Character definitions are created directly in Python.

## Defining Character Types

Character definitions specify parameters for creating new instances of characters.

```python
human = CharacterDef(
    name="Human",
    genders=["Male", "Female", "Non-binary"]
    lifespan=80,
    adolescent_age=13,
    adult_age=18,
    senior_age=65,
    extends="Base Character"
)
```
