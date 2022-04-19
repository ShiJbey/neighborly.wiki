# Neighborly's Entity-Component System

Neighborly has a custom entity-component system that integrates design from Unity's component-based architecture and the [esper](https://github.com/benmoran56/esper) Python ECS library.

## GameObjects

GameObjects represent entities within Neighborly. They have a collection of components, a name, and a unique ID number. GameObject instances have methods for modifying/retrieving its components and calling the _start_ and _destroy_ lifecycle methods. 

## Components

The _Component_ class is an abstract base class that defines lifecycle methods for component instances and manages a reference back to the GameObject that it's attached to

## System

_System_ is a protocol class that defines dunder-call method allowing users to specify functions and callable objects as valid systems.

## World

The _World_ manages all the active GameObjects, Systems, and Resources. Resources are shared object instances available to systems and can manage things like time, weather, and the engine.