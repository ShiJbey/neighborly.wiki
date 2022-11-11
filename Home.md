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
  <img src="https://img.shields.io/badge/status-unstable-critical?style=flat">
  <img src="https://img.shields.io/pypi/v/neighborly">
  <img src="https://img.shields.io/pypi/pyversions/neighborly">
  <img src="https://img.shields.io/pypi/l/neighborly">
  <img src="https://img.shields.io/pypi/dm/neighborly">
  <img src="https://img.shields.io/badge/code%20style-black-black">
  <img src="https://img.shields.io/badge/%20imports-isort-%231674b1?style=flat&labelColor=ef8336">
</p>

# Overview

Neighborly is a Python framework for generating and forward-simulating towns of
characters over large periods of time (decades to centuries). It uses a character-driven
social simulation that forward-simulates the lives of each character, their jobs,
routines, relationships, and life events. Users can specify custom characters,
residential/commercial buildings, occupations, life events, social actions, and more.

Currently, _Neighborly_ works best as a narrative data generator. When the simulation
ends, users can save the history of events, characters, relationships, and other stuff.

Neighborly was inspired by lessons learned from working with
[_Talk of the Town_](https://github.com/james-owen-ryan/talktown)
and aims to give people better documentation, simpler interfaces, and more opportunities
for extension and content authoring.

## Core Features

* Create custom characters, buildings, life events, and social actions
* Commandline interface (CLI) tool
* Configure the CLI using YAML text files
* Plugin architecture allows users to modularize and share their custom content
* Export simulation state to JSON for further data processing