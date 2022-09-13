In order to start developing with Cubic, let's go over some basic concepts integral to the engine.  
This guide will go over each core aspect of the engine, explaining how they work and how they relate to each other.

# Understanding the Entity Component architectural pattern
This engine is based off of an EC system, derived from a full [ECS](https://en.wikipedia.org/wiki/Entity_component_system).

Entities represent containers, or identifiers for collections of data. Each entity would act to simulate a gameobject in your world.

A component would represent 

# States
In Cubic, each section of a game is divided into portions we refer to as "Game States". In essence, this means our game is separated into a sequence of states that represent every important section of our game. Let's go over this in practice.

### Example Game Loop with States
When we start up our example game, we load into a start menu with options for starting the game, settings, etc. From there, clicking start would bring us to the beginning of our game. While we play our game, we could pause anytime, then resume or return to the initial start screen. Upon beating the game, we could be led to a credits screen where we view our results. All of these different sections could be represented in different "worlds" like this:

* Start Menu State
* Main Game State
* Settings State
* Pause State
* End State

<p align="center"><img height="150px" src="https://imgur.com/a/ciGBTgz"></p>