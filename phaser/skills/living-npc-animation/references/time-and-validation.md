# Simulation Time and Verification

## One simulation clock

Keep a single simulation rate with supported modes `x1`, `x2`, and `x5`. Derive scaled simulation delta or simulation timestamps once and use them for movement, physics, state-machine delays, eating/cooking durations, queue patience, task aging, and reservation leases. Keep UI transitions and real-world input responsive if the game's pause/speed design requires it.

Choose one time-scaling boundary:

- If Phaser Arcade Physics owns movement, configure its world/time system consistently with the simulation clock and avoid multiplying body velocity by the speed factor as well.
- If custom movement owns position, integrate with scaled simulation delta and keep physics/collision checks on that same time basis.
- If an existing state library uses real timers, wrap scheduling behind the simulation clock instead of mixing wall-clock time with game time.

Do not speed up only animations while orders and bodies remain at x1. Do not apply `x5` in the clock, movement, and physics independently. Pause/resume must freeze all simulation-owned timers and release no reservations by mistake.

## Automated invariants

Add or adapt focused checks using the project's existing test setup. Useful invariants include:

- An NPC's displacement is consistent with its maximum speed and elapsed simulation time; a walking actor does not jump to the next path point.
- A route avoids static blocked cells and diagonal corner cutting. A dynamic obstruction triggers waiting/avoidance or a bounded replan.
- A seat, station, queue slot, prepared order, and active task have at most one valid owner.
- Every terminal path (success, timeout, cancellation, no route, despawn) releases the reservations owned by that task.
- Stale order/task events cannot complete a newer task for the same actor.
- A server cannot bill the same guest twice; a cook cannot complete a cancelled order; a courier cannot deliver an order twice.
- The same scenario reaches equivalent simulation-time milestones at x1, x2, and x5, with all relevant timers affected consistently.

Keep random behaviors seeded for repeatable simulation checks when the project supports seeding.

## Runtime and visual walkthrough

Run the project through its existing start/build commands, open the actual game scene, and exercise real interaction events. Use the existing browser/visual QA helpers if present. Inspect at least one complete guest loop and the corresponding staff paths:

1. Guest walks to the restaurant, opens the door, enters, claims a table, pulls the chair, and sits.
2. Guest orders; a server walks to the table, then a chef walks to a station and cooks the matching order.
3. Server picks up and carries the ready order to the correct table; guest visibly eats.
4. Guest requests the bill; a server reaches the table, records payment once, and the guest stands, pushes the chair, and walks out.
5. A delivery order is picked up by a courier, carried along a route to a drop-off point, and completed after handoff.
6. Multiple guests/staff share a doorway and aisle without crossing walls, stacking into one point, or claiming the same seat/station.
7. Deliberately block a corridor or resource and confirm the affected agent waits, replans, cancels, or reassigns without teleporting or leaking a reservation.

Repeat representative scenes at `x1`, `x2`, and `x5`, and after pause/resume. Check that movement, animation cadence, cooking/eating time, queue patience, and order completion stay synchronized. If visual capture is available, keep the development overlay on and inspect routes, interaction anchors, reservations, agent state/job, and velocity. Check browser console errors and body/feet alignment while moving and sitting.

Report what was actually executed and observed. If the project or browser runtime is unavailable, provide code-level validation and list the visual walkthrough as not run; do not claim runtime success based only on static code review.

## Reference links

- [Phaser Arcade Physics](https://docs.phaser.io/phaser/concepts/physics/arcade)
- [PathFinding.js getting started](https://github.com/qiao/PathFinding.js/blob/master/docs/user-guide/getting-started.md)
- [XState documentation](https://stately.ai/docs/what-is-xstate)
- [Mistreevous repository and behavior tree features](https://github.com/nikkorn/mistreevous)
- [Yuka game AI library](https://github.com/Mugen87/yuka)
- [Recast Navigation introduction](https://github.com/recastnavigation/recastnavigation/blob/main/Docs/_1_Introduction.md)

