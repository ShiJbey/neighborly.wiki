# Settlement

Settlements are the starting point for the procedural generation process. They set the stage for the types of themes that might emerge from characters interactions, and are the firs t place that users have the ability to express their authorial intent for what the shape of the settlement will be. Settlements themselves are pretty simple, as they only manage a few fields: a name and a list of districts definitions.

Below is an example of a settlement definition inspired by Night City from _Cyberpunk 2077_. This settlement has the name "Night City" and 3 districts: City Center, Uptown, and Downtown. Each district ID corresponds to a separate district definition that we provide in a separate file with district data.

```yaml
# settlements.yaml

night_city:
  settlement_name: Night City
  districts:
    - city_center
    - uptown
    - downtown
```

```yaml
# districts.yaml

city_center:
  display_name: City Center
uptown:
  display_name: Uptown
downtown:
  display_name: Downtown
```

## Districts

Settlements are divided into districts. Each district defines what types of businesses exist within it and the character types that exist within it. So continuing our Night city example, we define districts within their own YAML file. Each district has a display name, text description, lists of business/residence/character types that can spawn there, and a number of residential/commercial building slots. Currently, districts cannot have subdistricts.

## Generating settlement names

Users should define new `SettlementGenerator` classes to customize their procedural settlements. By default, the settlement name is generated using Tracery, but the name generator could be swapped out for something like a GPT-2 model.

## Defining Settlements

We define simulation data directly within Python. The most common advice for simulations is to define the data in a separate file type like YAML, JSON, or XML. However, placing the data directly within python is a simpler solution and allows users to easily import definitions from other
packages.

```python
farming_district = DistrictDef(
    # The name of the district (str or string factory)
    name="Farming District",
    # The business types that can spawn in this district
    business_types=[
        # Businesses types may also contain object that override the spawn
        # table for this specific district
        BusinessSpawnInfo(
            name="farm",
            max_instances=2,
            spawn_frequency=3
        )
    ],
    # The types of characters that can spawn in this district
    character_types=[
        "farmer"
    ]
    # The max amount of buildings that can exist in this district
    lots=10
)

market_district = DistrictDef(
    name="Market District",
    business_types=[
        "shop"
    ],
    residence_types=[
        "apartments"
    ]
    lots=10
)

entertainment_district = DistrictDef(
    name="Entertainment District",
    business_types=[
        "brothel", "casino", "bar"
    ],
    lots=10
)

upper_class_residences = DistrictDef(
    name="Upper Class Residences"
    residence_types=[
        "large house"
    ],
    character_types=[
        CharacterSpawnInfo(
            name="nobles",
            spawn_frequency=1
        )
    ]
    lots=10
)

settlement = SettlementDef(
    name="basic-settlement",
    settlement_name=using_tracery("#settlement-name#")
    districts=[
        "farming_district",
        "market_district",
        "entertainment_district",
        "upper_class_residences"
    ]
)
```
