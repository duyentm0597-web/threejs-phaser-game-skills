---
name: living-npc-animation
description: Build or repair continuous, visible NPC movement and restaurant work cycles in Phaser games, including guests, servers, cooks, delivery couriers, queues, navigation, reservations, animation states, and x1/x2/x5 simulation speed. Use when Restaurant Tycoon NPCs must physically travel and interact instead of teleporting or merely switching sprites.
---

# Living NPC Animation

Implement a restaurant simulation in which NPCs visibly move through the world and complete jobs through real, observable interactions. A guest should enter, reach and use a seat, order and eat, call for the bill, meet a server, pay, and leave. Staff should walk to the kitchen, tables, pickup counter, or delivery point as their jobs require.

## Workflow

1. Inspect the active project before editing: Phaser version, scenes, coordinate system, render order, update loop, collision setup, pathfinding, behavior/state libraries, animation assets, save format, and current NPC code. Reuse existing systems. Do not fork or install a second copy of an existing library.
2. Identify the project-owned source of truth for NPC state, orders, seats, kitchen stations, queues, and simulation time. Keep gameplay state separate from sprite animation and rendering.
3. Read [movement-navigation.md](references/movement-navigation.md) for continuous motion, pathfinding, collision, and optional Yuka/Recast choices.
4. Read [restaurant-workflows.md](references/restaurant-workflows.md) for guest, server, chef, delivery, reservations, queues, and recovery flows.
5. Read [time-and-validation.md](references/time-and-validation.md) before changing simulation speed, timers, or verification.
6. Implement one end-to-end guest cycle first, then connect staff and delivery tasks through the same movement, reservation, and event systems.
7. Run the existing project checks and inspect the running game visually when the user asks for implementation or verification. Report which paths were observed and any remaining edge cases.

## Required behavior

- NPC movement is continuous and collision-aware. A path is a set of targets; a movement controller turns each target into velocity or a swept step every simulation update. Do not teleport an NPC between path points or replace motion with a sequence of stationary images.
- Use one motion owner per NPC. Do not let Phaser physics, a custom integrator, Yuka, and tweens all write the same position at once.
- Use explicit arrival and interaction events. Do not advance to eating, cooking, pickup, payment, or exit merely because a timer elapsed while the NPC was still in transit.
- Reserve seats, tables, stations, queue places, and pickup/drop-off spots before routing to them. Reservations have an owner and a release path on arrival, cancellation, timeout, reroute, and failure.
- Drive directional walking, carrying, sitting, eating, cooking, payment, door, and chair animations from gameplay state plus actual motion. Stop the walk cycle at rest and keep the feet/interaction anchor aligned to the world position.
- Route NPCs around static furniture and resolve nearby moving NPCs locally. Detect blocked or stalled agents, replan with a cooldown, and recover without duplicate jobs or leaked reservations.
- Advance NPC timers and reservation leases using the simulation clock at x1, x2, and x5. Apply time scaling once across movement, physics, animations, orders, queues, and timers.

## Choosing the existing stack

- Prefer the project's current path planner and physics engine. For a small Phaser top-down or isometric restaurant, a walkability grid with A* and a lightweight local avoidance step is usually sufficient.
- Use PathFinding.js when it is already present or fits the project's grid. Keep its route planning separate from continuous movement and moving-NPC avoidance.
- Use XState when the project needs explicit, inspectable lifecycle transitions. Use Mistreevous when the project already expresses decisions as behavior trees or needs guarded, asynchronous tasks. Avoid two libraries owning the same lifecycle.
- Add Yuka only when steering, perception, or many simultaneously moving agents provide a concrete benefit. Keep Yuka's steering result as the single velocity intent consumed by the Phaser motion owner.
- Add Recast/Detour only when authored polygon navigation, complex 3D geometry, or connected multi-floor navmeshes justify it. It is usually excessive for a compact 2D restaurant.
- Do not add a dependency just to implement one animation or a small route. Check the project's dependency lockfile and existing conventions first.

## Completion evidence

For NPC work, describe the state flow and movement ownership. Verify that a representative guest and the assigned staff physically traverse their routes, that seats/stations cannot be double-claimed, and that blocked routes recover. When visual access is available, inspect a live run at x1, x2, and x5 with path/interaction diagnostics visible. Use [time-and-validation.md](references/time-and-validation.md) for the runtime and visual checklist.

