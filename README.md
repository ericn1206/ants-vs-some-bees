# ants-vs-some-bees
tower defense game inspired by plants vs. zombies, developed by cs61a course staff. demonstrates mastery of object oriented programming (OOP) paradigm.

> **Note:** This repository is a technical overview and documentation only. To comply with UC Berkeley academic policy, the source code is kept in a private repository.

In Ants Vs. SomeBees, the player must defend their Queen and colony from an invading swarm of bees. By strategically placing various types of ants with unique abilities (attacking, food gathering, or defending), players manage their food resources to defeat the bee fleet, enough before they reach the end of the tunnel.

## Learning Objectives:
- **Inheritence & Polymorphism:** Implemented a complex class hierarchy where the specific types of Ant inheret from `Ant` or `ContainerAnt` class
- **Recursive Logic:** Navigated linked `Place` objects to find the nearest target in tunnel
- **State Management:** Handled game-wide variables, including food, time and health, across many object instances.

## Game Logic: 
- **Mechanics:** Players spend food to place ants in a series of linked Place objects (tunnels).
- **Win/Loss:** Ants win by defeating the bee fleet; bees win if they reach the `AntHomeBase` or destroy the `QueenAnt`.
- **Turn Logic:** Each turn, bees move or sting, and ants perform unique actions (e.g., gathering food, throwing leaves, or exploding).

## Key Techinical Implementations:
- Spatial Navigation: Implemented nearest_bee using linked-list traversal across `Place` objects to find targets.
- Dynamic Attributes: Used class and instance attributes to manage cooldowns (`HungryAnt`) and range bounds (`ThrowerAnt` subclasses).
- Environment Interaction: Overrode `add_insect` in Water places to handle "waterproof" logic for different insect types, etc.
