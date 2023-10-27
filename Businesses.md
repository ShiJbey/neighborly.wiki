# Businesses

Businesses are places where characters work. They are also "hubs" of social activity where characters can meet coworkers and other people who frequent the establishment. Below is an example of a business definition in JSON. Neighborly uses this data to create Business GameObjects.

```json
{
  "blacksmith_shop": {
    "name": "Blacksmith Shop",
    "spawn_frequency": 1,
    "max_instances": 2,
    "min_population": 10,
    "owner_role": "blacksmith",
    "employee_roles": {
      "blacksmith_apprentice": 1
    }
  }
}

```
