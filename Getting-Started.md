# Getting Started

This page should help new users get started with downloading Neighborly, configuring their simulation, running the simulation, and inspecting the final output.

## Installation

Neighborly is available to download from PyPI. Please use the following command to install the latest release.

```bash
python3 -m pip install neighborly
```

If you plan to use Neighborly as a dependency within a larger project. It is recommended that you specify the specific release in your `pyproject.toml` or `requirements.txt` files. For example, `neighborly==2.*`. Neighborly's function and class interfaces may change drastically between releases, and this will prevent errors from appearing in your code if an updated version of Neighborly breaks something you rely on.

## Neighborly's core content types

Neighborly is a data-driven framework. So, before we can generate a settlement and simulate the characters' lives, we need to feed the simulation content that it can use. We refer to each piece of content as a content definition. Neighborly has eight (8) main built-in content definition types (listed below).

- [[Settlements|Settlements]]: Different types of settlements that could be generated
- [[Districts|Districts]]: The regions within a settlement
- [[Businesses|Businesses]]: Places where characters work
- [[Residences|Residences]]: Places where characters live
- [[Characters|Characters]]: The characters that make everything run
- [[Job Roles|Job Roles]]: Roles that characters can work at businesses
- [[Skills|Skills]]: Skills that characters can cultivate during their lives
- [[Traits|Traits]]: Describe characters' personalities, relationship statuses, faction affiliations, etc.

## Getting starting data

## Designing your first settlement

## Adding a business type

## Adding a residence type

## Adding a character type

## Adding a trait

## Exporting the simulation to JSON

One of the core features of Neighborly is being able to export the simulation to JSON for later data processing and visualization. Add the following line to the bottom of your script to have it write out the current state of the simulation. This will create an `output.json` file in your current directory.

```python
def main():

    # ... previous code omitted

    with open("output.json", "w", encoding="utf-8") as file:
        file.write(sim.to_json())
```
