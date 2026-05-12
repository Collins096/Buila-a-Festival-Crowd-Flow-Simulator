# Festival Gate Simulation

A JavaScript simulation project that models attendee flow through multiple festival gates during different time blocks.

The program processes attendees through gates based on gate capacity, handles overflow attendees, reroutes excess attendees to the next available gate, and generates a throughput summary.

---

## Features

- Simulates festival gate traffic
- Processes attendees based on gate capacity
- Detects queue overflow
- Automatically reroutes overflow attendees
- Tracks total attendees processed per gate
- Supports multiple simulation periods (Morning and Night)

---

## Technologies Used

- JavaScript (ES6)

---

## Project Structure

### Gate Object Example

```js
{
  id: "North",
  capacity: 5,
  queue: [3, 6, 2, 4]
}
```

### Properties

- `id` → Gate name
- `capacity` → Maximum attendees processed per tick
- `queue` → Attendees arriving at each tick

---

## Functions

### initializeThroughput()

Creates an object to track processed attendees for each gate.

### processGateFlow()

Processes attendees at a gate for a specific tick and returns:
- processed attendees
- overflow attendees

### rerouteOverflow()

Sends overflow attendees to the next gate in the array.

### handleGateAtTick()

Handles processing, overflow detection, rerouting, and throughput updates for a single gate.

### printSummary()

Prints the final throughput summary.

### simulateFestival()

Runs the full festival simulation across all ticks and gates.

---

## Example Output

```bash
Morning Simulation

Tick 1

Processing North...
3 attendees arriving.

Processing East...
2 attendees arriving.

Throughput Summary
North: 15 attendees processed
East: 12 attendees processed
South: 7 attendees processed
West: 8 attendees processed
```

---

## How to Run

1. Save the file as `script.js`
2. Open terminal
3. Run:

```bash
node script.js
```

---

## Learning Concepts Practiced

- Arrays
- Objects
- Loops
- while loops
- for...of loops
- for...in loops
- Functions
- Conditionals
- Increment and decrement operators
- Modulo operator
- Object property access
- Simulation logic

---

## Author

Collins Mwangi