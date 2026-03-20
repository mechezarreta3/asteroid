# Asteroids: OOP Learning Project

This project is a functional recreation of the classic arcade game *Asteroids*, developed as a hands-on exercise to learn **Object-Oriented Programming (OOP)** and game loop architecture using Python and Pygame.

---

## 🏗 Technical Architecture

The game's design emphasizes clean class hierarchies and automated object management:

* **Inheritance:** The `CircleShape` class serves as the base for all mobile entities. `Player`, `Asteroid`, and `Shot` inherit from this base to share position, velocity, and collision logic.
* **Static Containers:** The project utilizes the "containers" pattern. By assigning `pygame.sprite.Group` objects to class-level `containers` fields, every new instance of a class is automatically added to the correct update and draw groups upon initialization.
* **Polymorphic Methods:** Every entity implements its own version of `update()` and `draw()`, allowing the main game loop to process all objects uniformly through their respective sprite groups.

---

## 🛠 Features

### Physics & Collision
* **Radial Collision:** Uses a distance-based calculation within the `CircleShape` class to detect overlaps between objects.
* **Vector Movement:** All movement is handled via `pygame.Vector2` math, incorporating delta time ($dt$) to ensure frame-rate independent physics.


### Entity Behaviors
* **Asteroid Splitting:** When an asteroid is hit by a shot, the `split()` method handles its destruction. If the asteroid is larger than the minimum radius, it spawns two smaller asteroids with adjusted velocities and randomized angles.
* **Ship Mechanics:** The `Player` class handles rotation, forward/backward thrust, and a projectile firing system with a built-in `shoot_cooldown_timer` to regulate the fire rate.
* **Automated Spawning:** The `AsteroidField` class manages a timer to spawn new asteroids at random screen edges with randomized trajectories.

### Debugging & Logging
* **State Snapshots:** The `logger.py` module captures periodic snapshots of all active sprites, including their position, velocity, and rotation.
* **Event Tracking:** Specific game events, such as `player_hit` or `asteroid_split`, are recorded to a JSONL log file for post-game analysis.

---

## 📂 File Overview

| File | Primary Responsibility |
| :--- | :--- |
| `main.py` | Orchestrates the game loop, group management, and collision logic. |
| `circleshape.py` | Base class for position, radius, and collision detection. |
| `player.py` | Logic for the player's triangle sprite, movement, and shooting. |
| `asteroid.py` | Logic for asteroid movement and the splitting mechanic. |
| `asteroidfield.py` | Logic for timed asteroid spawning along screen boundaries. |
| `shot.py` | Logic for projectile movement and rendering. |
| `logger.py` | Utility for logging game state and events to JSONL files. |
| `constants.py` | Centralized configuration for game balance and settings. |

---

## 🕹 Controls

* **W / S**: Move Forward / Backward
* **A / D**: Rotate Left / Right
* **Space**: Fire Cannon