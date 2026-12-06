# Restaurant Workflows and Reservations

## Keep ownership explicit

Represent each NPC's task and each scarce location as data. A task has an ID, owner, destination, status, and cancel/complete events. A seat, table, cooking station, queue slot, doorway lane, or handoff point has a state and reservation owner. Rendering reads these records; sprites do not become the source of truth.

Use one lifecycle authority per agent. XState works well for explicit states, guards, and events. Mistreevous works well for projects already using behavior trees to choose jobs, wait, retry, or abort. If both are present, define a clear boundary: the state machine owns lifecycle/interaction transitions, while the behavior tree only chooses or prioritizes work. A single action must not be completed by both systems.

## Guest cycle

Implement each step as a state with an entry action and a completion event. Travel states complete only on physical arrival; interaction states complete on an animation event or simulation-time action timer.

| State | Required visible action | Completion / next state |
| --- | --- | --- |
| `arrive` | Walk along an exterior approach to the entrance | Reach the door interaction point |
| `openDoor` | Face and open the door; wait for doorway clearance | Door reports open and the threshold is available |
| `enter` | Walk across the threshold into the restaurant | Reach the interior holding point |
| `queue` | Claim a queue slot and walk to its marker | A table is assigned or the guest leaves after patience expires |
| `approachSeat` | Claim a seat/table and walk to its approach point | Reach the correct side of the chair |
| `pullChair` | Pull the chair out with a short visible action | Chair is in the sit position |
| `sit` | Turn, sit, and stop walking | Stable seated pose; request menu/order |
| `order` | Signal or speak to the server | Order ID is accepted and queued |
| `waitForFood` | Wait, check the room, or make a small idle gesture | Matching order is delivered to this table |
| `eat` | Play an eating animation and update hunger/satisfaction | Meal completes or a cancellation rule fires |
| `requestBill` | Raise a hand or use the bill interaction | A billing task is placed in the service queue |
| `waitForPayment` | Stay seated while the server approaches | Server reaches the table and payment is recorded |
| `leaveSeat` | Stand, return/push chair, then walk to the exit | Chair/table reservation is released when physically clear |
| `exit` | Walk out through the door and despawn after leaving view | Guest session closes |

When assets do not have a dedicated action frame, use an existing directional idle/gesture or a small tween on the chair/prop. Keep the NPC's gameplay position stable during the interaction. Never fake a complete guest journey with sprite swaps at one coordinate.

## Seats, tables, and queue slots

Reserve before routing. Make acquisition atomic: a table or seat is either free or owned by one guest/party, never claimed by two agents in the same update. For a party, reserve the whole set of required seats as one operation and roll back all of them if any seat is unavailable.

Use explicit states such as `free`, `reserved`, `occupied`, `needsCleaning`, and `disabled` where applicable. A reservation should contain at least the resource ID, owner/task ID, claim time, and expiry/lease time. Renew it while the owner is moving or interacting. Release it on successful exit, route failure, cancellation, despawn, or lease expiry. Ignore stale completion events whose task ID no longer matches the owner.

Queue slots are physical standing markers with per-agent ownership. When a party advances, move each waiting guest to the next slot through the normal movement controller. Keep one queue order and prevent duplicate dequeue/assignment events. If the guest's patience ends, remove them from the queue, free their slot, and close their task.

## Server and payment cycle

Give each service task a stable ID and table/customer target. A waiter accepts one active task at a time unless the game explicitly models carrying multiple orders. Route to an approach anchor beside the table, stop and face the guest, play the take-order or handoff action, and emit the matching completion event.

For food delivery, route from the table to a kitchen pickup anchor, reserve the prepared order there, play a pickup/carry animation, then route to the target table. Verify the order ID at pickup and delivery so a late/stale task cannot deliver a cancelled order. Carrying state controls the tray/hand pose; motion still comes from the same movement controller.

For billing, the guest's request creates a billing task. A server picks it up, walks to that guest's table, reaches the interaction anchor, records payment exactly once, then signals `payment.complete`. The guest leaves only after that event. A queue dispatcher should apply role skills, distance, workload, and task age; use age to prevent low-priority work from waiting forever.

## Chef and kitchen cycle

The kitchen dispatcher assigns an order to a qualified chef and a compatible station. Reserve the station before sending the chef. The chef walks to the station, turns toward it, prepares/cooks/plats using simulation-time durations, and emits `order.ready` with the same order ID. Do not mark food ready just because a global timer elapsed if the assigned cook was cancelled or never reached the station.

Stations have capacity and capability tags. If every compatible station is occupied, keep the order in a visible pending queue and retry when capacity changes. On cancellation, release the station. On completion, make the order available at a pickup anchor so a server or courier can claim it exactly once.

## Delivery courier cycle

Create a delivery job only after the order is ready or after the game explicitly dispatches it earlier. Assign one courier, reserve the pickup order, and route the courier to the pickup anchor. Play a pickup animation, then route along the external delivery path to the customer's doorstep/drop-off marker. Complete delivery only after arrival and handoff. Then route the courier back to the restaurant or to a clearly defined next dispatch point.

For a compact map, an outside route can cross a scene boundary or follow a short chain of world-space waypoints. Keep it continuous. If a destination cannot be reached, retain the order safely, reassign the courier, or mark the delivery failed with a visible recovery path; do not silently remove the order.

## Staff queues, priorities, and failure recovery

Use a dispatcher that selects eligible work by role capability, destination validity, distance, workload, and waiting age. Age tasks so repeated new orders do not starve older ones. Use stable IDs and status transitions (`queued`, `claimed`, `inProgress`, `completed`, `cancelled`) to prevent duplicate assignment.

When a worker or destination becomes unavailable, cancel or reassign the task through the dispatcher. Clear only reservations owned by that task. A guest with no table can remain in a queue or leave according to patience; a cook with no station waits for capacity; a blocked waiter reroutes or drops the task back into the queue; a courier with a failed route keeps ownership of the order until reassignment. Surface the failed state in development diagnostics.

## Animation state machine

Keep animation state separate but derived from gameplay and velocity. At minimum support directional `idle`, `walk`, `carry`, `sit`, `eat`, `interact`, `cook`, `pay`, `openDoor`, `pullChair`, and `recover/wait` states when matching assets exist. Use transition guards to avoid restarting the same animation every frame. Face the active target during stationary interactions; while walking, choose facing from actual velocity. Return to idle when speed is below a small threshold.

