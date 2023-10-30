<h1 align="center">
  <img
    width="150"
    height="150"
    src="https://user-images.githubusercontent.com/11076525/165836171-9ffdea6e-1633-440c-be06-b46e1e3e4e04.png"
  >
  <br>
  Neighborly
</h1>

<p align="center">
  <img src="https://img.shields.io/pypi/v/neighborly">
  <img src="https://img.shields.io/pypi/pyversions/neighborly">
  <img src="https://img.shields.io/pypi/l/neighborly">
  <img src="https://img.shields.io/pypi/dm/neighborly">
  <img src="https://img.shields.io/badge/code%20style-black-black">
  <img src="https://img.shields.io/badge/%20imports-isort-%231674b1?style=flat&labelColor=ef8336">
</p>

# Overview

Neighborly is an extensible agent-based settlement simulation. It was built to be a tool for emergent narrative storytelling research. Neighborly generates a virtual settlement and simulates the individual lives of its residents over multiple generations. It models the characters' traits, statuses, relationships, occupations, life events, and more. Neighborly tracks all the life events (starting a new job, falling in love, turning into a demon, etc.), and these become the building blocks for creating emergent stories about characters and their legacies. The entire history of the settlement and its generations of characters is then made available for data analysis or as content for other applications such as games.

Neighborly's was inspired [_Talk of the Town_](https://github.com/james-owen-ryan/talktown), another settlement simulation for emergent narrative storytelling research. It also draws inspiration from commercial world-simulation games like _Caves of Qud_, _Dwarf Fortress_, _Crusader Kings_, _RimWorld_, and _WorldBox_. It aims to be an easily customizable simulation that can adapt to various narrative settings and support research or entertainment projects.

# How to use this wiki

This wiki explains the core building blocks of Neighborly and how to get started simulating your own procedurally generated settlements. If you're looking for a tutorial or would like to try Neighborly without downloading it, we recommend that people visit [Google Colab notebook](https://colab.research.google.com/drive/1WxZnCR8afekfBl-vI6WcIcS6OhRGdkam?usp=sharing).

# Problems with the wiki

If you notice any error within the wiki, please file an issue and state where the repository maintainers can find the error. Errors can be anything ranging from typos to sample code that doesn't work. Thank you for helping to make Neighborly a tool for people to learn and experiment with.

# Installation

Neighborly is available to download from PyPI. Please use the following command to install the latest release.

```bash
python3 -m pip install neighborly
```

If you plan to use Neighborly as a dependency within a larger project. It is recommended that you specify the specific release in your `pyproject.toml` or `requirements.txt` files. For example, `neighborly==2.*`. Neighborly's function and class interfaces may change drastically between releases, and this will prevent errors from appearing in your code if an updated version of Neighborly breaks something you rely on.

# Neighborly's core content types

Neighborly is a data-driven framework. So, before we can generate a settlement and simulate the characters' lives, we need to feed the simulation content that it can use. We refer to each piece of content as a content definition. Neighborly has eight (8) main built-in content definition types (listed below).

- [[Settlements|Settlements]]: Different types of settlements that could be generated
- [[Districts|Districts]]: The regions within a settlement
- [[Businesses|Businesses]]: Places where characters work
- [[Residential Buildings|Residences]]: Places where characters live
- [[Characters|Characters]]: The characters that make everything run
- [[Job Roles|Job Roles]]: Roles that characters can work at businesses
- [[Skills|Skills]]: Skills that characters can cultivate during their lives
- [[Traits|Traits]]: Describe characters' personalities, relationship statuses, faction affiliations, etc.

