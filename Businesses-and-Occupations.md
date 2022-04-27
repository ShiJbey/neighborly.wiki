## Businesses

_**Businesses**_  are where characters go to work each day. Businesses have a name and _BusinessType_ reference with configuration data.

### Business Types

## Occupations

_**Occupations**_ track job information specific to a particular character.

### Occupation Definition

_OccupationDefinitions_ hold configuration data about the different types of jobs available in the town.

OccupationDefinitions have the following settings:
* **_name: str_** The name of this occupation
* 
* **_eligibility\_fn: Callable[[GameObject], bool]_, optional** This is optional in the constructor but allows you to define preconditions that need to be met before someone is eligible for a specific job position

