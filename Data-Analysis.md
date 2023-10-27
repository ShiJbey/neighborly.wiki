Neighborly is a content generator and is meant to be used to power games and other
media. Therefore, Neighborly supports exporting the simulation to JSON. We offer
users the `NeighborlyJSONExporter` class to serialize their simulations. It accepts
a `Simulation` instance as input and returns a JSON string.

Please note that you **cannot** re-instantiate a simulation from JSON.

An example of exporting the simulation in a custom script is given in the sample,
`samples/talktown.py`.

```python
# .
# .
# .
# other code

with open(output_path, "w") as f:
    data = NeighborlyJsonExporter().export(sim)
    f.write(data)
    print(f"Simulation data written to: '{output_path}'")
```

## TypeScript pseudocode for the JSON

```TypeScript
interface GameObject {
    id: int;
    name: string;
    archetype?: string;
    components: {
        type: string;
        // component-specific attributes
        // ...
    }[];
}

interface LifeEvent {
    name: string;
    roles: {
        name: string;
        gid: number;
    }[];
    // Other event-specific metadata
    // ...
}

interface Relationship {
    owner: number;
    target: number;
    friendship: number;
    romance: number;
    tags: number;
    modifiers: string[];
}

interface Simulation {
    number: seed;
    date: string;
    gameobjects: Record<string, GameObject>
    town: {
        name: string;
        population: number;
    },
    land: {
        length: number;
        width: number;
        grid: number[][];
    };
    resources: Record<string, any>;
    events: LifeEvent[];
    relationships: Record<string, Record<string, Relationship>>;
}
```
