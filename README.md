# Conway’s Game of Life — Zombie Variant 🧟‍♂️

This project is a Python implementation of **Conway’s Game of Life** with an additional **Zombie** state and mutation rules.  
It includes a full test suite written using Python’s built-in `unittest` framework.

This repository demonstrates:
- Cellular automata logic
- State-based simulations
- Deterministic testing using controlled randomness

---

## 🧠 Cell States

Each cell on the grid can be in one of three states:

| Value | State   |
|------:|---------|
| 0     | DEAD    |
| 1     | ALIVE   |
| 2     | ZOMBIE  |

---

## ⚙️ Rules Overview

### Zombie Rules
- A **zombie survives** if it has at least one **alive neighbor**
- A **zombie dies** (starves) if it has no alive neighbors

### Dead Cell Rules
- A **dead cell becomes ZOMBIE** if total neighbors (alive + zombie) = 4
- A **dead cell becomes ALIVE** if it has exactly 3 alive neighbors
- A dead cell may **mutate into a zombie** with a small probability

### Alive Cell Rules
- An alive cell becomes a **zombie** if it has **2 or more zombie neighbors**
- An alive cell survives if it has **2 or 3 alive neighbors**
- Otherwise, it dies

---

## 🧪 Mutation Probability

```python
MUTATE_PROB = 0.0025
