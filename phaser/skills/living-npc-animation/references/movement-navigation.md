# Continuous Movement and Navigation

## Establish one movement owner

First identify the project's coordinate and motion model: orthogonal top-down, isometric, tile-based, or free-form. Keep the sprite's feet or capsule center as the navigation anchor. Convert path cells, table interaction points, and rendered positions through one shared world-to-grid mapping.

Choose exactly one system to integrate each NPC's position:

- **Phaser Arcade Physics:** use a physics body, its velocity, and colliders/overlaps. Let Phaser advance the body through the Scene update. Set velocity from the active route and stop it on arrival or while performing a stationary interaction.
- **Custom motion:** compute velocity and integrate position once with elapsed simulation time. Use swept collision or a fixed simulation step if fast movement can cross blockers between frames.
- **Yuka steering:** use Yuka as the intent/steering layer only when useful, then pass its result to one Phaser/custom movement owner. Synchronize positions in a single documented direction.

Never set a moving character directly to the next waypoint. A simple controller is:

```js
function moveToward(agent, target, dtSeconds) {
  const delta = target.clone().subtract(agent.position);
  if (delta.length() <= agent.arriveRadius) {
    agent.stopAt(target);
    agent.emit("waypoint.arrived");
    return;
  }

  const desired = delta.normalize().scale(agent.walkSpeed);
  const avoidance = agent.avoidanceForNearbyAgents();
  const velocity = desired.add(avoidance).clampLength(0, agent.maxSpeed);
  agent.motionOwner.setVelocity(velocity.x, velocity.y);
  agent.setWalkAnimationFromVelocity(velocity);
}
```

Adapt this sketch to the project's vector and physics APIs. Avoid mutating shared path points or applying `dt` twice: Phaser velocity is a rate, while a custom integrator applies `velocity * dtSeconds` to position.

## Separate global routing from local avoidance

Treat these as different jobs:

1. **Global path:** find a corridor from the current tile/polygon to a usable interaction anchor while excluding static walls, counters, closed doors, and furniture.
2. **Local steering:** preserve personal space around moving guests and staff, slow at doorways and aisle merges, and avoid opposing traffic.
3. **Interaction approach:** finish at the table side, chair pull point, counter side, cooking station, or delivery handoff point. Do not route to a sprite's visual center when the NPC needs to stand beside it.

The planned route must remain walkable after smoothing. If diagonal travel is enabled, prevent corner cutting across blocked cells. Rebuild or replan when the destination moves, a route segment becomes blocked, a door changes state, or the agent stops making progress. Do not run A* every render frame.

## PathFinding.js guidance

When PathFinding.js is the project's chosen planner:

- Build a walkability grid from static geometry and convert pixel/map coordinates to grid cells in one helper.
- Use the pathfinder's diagonal and corner-crossing options deliberately; furniture corners must not become shortcuts through solid tiles.
- Keep table, seat, kitchen, and doorway approach anchors on walkable cells.
- Reuse the static map where appropriate, but check the installed version's mutation behavior. If a search mutates grid node state, give each search a clone so concurrent or repeated searches do not corrupt later results.
- Simplify paths only if the shortcut stays inside the walkable region and still respects interaction lanes.
- Keep dynamic NPC positions out of the static map. Use local avoidance for temporary traffic; temporarily replan around a genuinely blocked corridor rather than treating every moving character as permanent geometry.

## Local avoidance and bottlenecks

Use Arcade colliders, overlap sensors, short-range separation, or a small steering rule already used by the project. Apply a speed limit after combining desired velocity and avoidance. Prioritize keeping an agent inside its walkable corridor; avoidance must not push it through a counter or into a chair.

At one-cell doors and narrow aisles, use a small right-of-way rule or lane reservation. Waiting agents should stop at a holding point before the doorway, not crowd its collision shape. Avoid deadlocks by assigning a yielding side or letting the current corridor owner pass first.

Track progress over a short simulation-time window. If an agent is not getting closer to its next waypoint:

1. Stop it safely and release any corridor claim it no longer holds.
2. Recompute a route from its current cell to the same reserved destination, with a short retry cooldown.
3. If no route exists, wait at a safe holding point, request a different resource/worker assignment, or send a visible recoverable error to the simulation.
4. After a bounded number of failed attempts, cancel the job and release all reservations. Do not teleport to hide the failure.

## Optional libraries

- **Yuka:** useful when the game needs a shared vehicle/steering model, separation, pursuit, perception, or many mobile agents. It is independent of Phaser, so map X/Y coordinates carefully and avoid letting its update loop compete with Phaser body updates. Keep it optional for a small restaurant.
- **Recast/Detour:** useful for polygon navmeshes, complex authored walkable shapes, multi-level routes, or 3D navigation. Bake/export navmesh data and handle runtime query/crowd movement deliberately. For a 2D tile or small grid layout, PathFinding.js plus local avoidance is simpler.

## Visual diagnostics

Add a development-only view that can show the static walkable grid/navmesh, the current route, the next waypoint and arrival radius, agent velocity/facing, collision body, reservation owner, blocked/stuck timer, and current state/job. Keep the overlay switchable and make sure it reflects the same world coordinates used by movement.

