In order to start developing with Cubic, let's go over some basic concepts integral to the engine.  
These concepts are used as the core structural aspect of how every program with the engine is made. This guide will go over each aspect, explaining how they work and how they relate to each other.

# Understanding the Entity Component architectural pattern
This engine is based off of an EC system, derived from a full [ECS](https://en.wikipedia.org/wiki/Entity_component_system).
In essence, this means that you'll create "entities" that act as containers or identifiers for collections of data, that you attribute data, or  "components" to.

