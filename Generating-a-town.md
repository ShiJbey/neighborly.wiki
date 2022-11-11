# Generating a town

After installing Neighborly, you can run it from the command line using `neighborly -o new_town.json` or `python -m neighborly -o new_town.json`.

This will generate the history for a town using the included _Talk of the Town_ plugin. So, the town will feature businesses and occupations based on mid-19th-century to mid-20th-century middle America.

When the simulation ends, there will be a new file created in your current working directory called, `new_town.json`. Inside it is all the data generated during the simulation.

Inside it should look something like this:
```javascript
{
   // previous data
   "4": {
            "id": 4,
            "name": "GameObject(4)",
            "components": [
                {
                    "type": "GameCharacter"
                },
                {
                    "type": "Routine"
                },
                {
                    "type": "Age"
                },
                {
                    "type": "CharacterName"
                },
                {
                    "type": "WorkHistory",
                    "history": [
                        {
                            "occupation_type": "Insurance Agent",
                            "business": 102,
                            "start_date": "1851-08-19T12:00.000z",
                            "end_date": "1856-06-19T06:00.000z"
                        }
                    ]
                },
                {
                    "type": "LifeStages"
                },
                {
                    "type": "PersonalValues"
                },
                // Other components
            ]
        }
    // ... the rest of the file
}
```


