# Job Roles

Job Roles define the requirements and effects associated with various occupations that characters can have while working in the settlement. Like other pieces of data, Job Roles can be defined using YAML and loaded into the simulation before running. Job Roles can be shared across business types to save authoring time. Below are the traits associated with job roles.

- `definition_id`: The ID of this job role (unique among other roles).
- `name`: A display name used for debugging and generating character descriptions
- `job_level`: The general amount of prestige or socioeconomic status associated with the job role.
- `requirements`: A list of precondition functions
- `effects`: A list of effects applied when the character gains an occupation with this role.
- `monthly_effects`: list of effects applied every month the character holds the job. (These effects are not reversible). ⚠️This feature is not yet implemented.

Below are examples of a Blacksmith and Blacksmith Apprentice job roles:

```python
blacksmith:
  display_name: Blacksmith
  job_level: 2
  requirements:
    - type: SkillRequirement
      skill: blacksmithing
      level: 50
  monthly_effects:
    - type: IncreaseSkill
      skill: blacksmithing
      amount: 1

blacksmith_apprentice:
  display_name: Blacksmith Apprentice
  job_level: 1
  monthly_effects:
    - type: IncreaseSkill
      skill: blacksmithing
      amount: 3
```

## How do I use Job Roles?

Job roles are referenced within Business definitions. Take the Blacksmith Shop business definition below. notice there are two places where we use job roles -- the `owner_role` field and the `employee_roles` field. For a more in-depth discussion of business definitions, please see the [[Businesses|Businesses]] page.

```yaml
blacksmith_shop:
  name: Blacksmith Shop
  spawn_frequency: 1
  max_instances: 2
  min_population: 10
  owner_role: blacksmith # <---- the JobRole ID for the owner
  employee_roles:
    blacksmith_apprentice: 1 # <--- The JobRole ID of employees mapped to the number of that role available
```