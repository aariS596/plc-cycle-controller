# plc-cycle-controller
# PLC Cycle Controller (Simulated Siemens S7-1200)

A timed multi-step cycle controller written in ladder logic and tested in the Virtuino Circuits simulator. It models a simplified sterilizer-style process (heat, hold, vent) with safety interlocks and fault handling.

## Features
- Latching start/stop (seal-in) with a door interlock
- Three chained on-delay timers sequencing HEAT (5 s), HOLD (5 s), and VENT (3 s)
- Cycle counter that flags after 3 completed cycles
- Fault handling: door opened mid-cycle or e-stop pressed latches a fault, turns on an alarm, and blocks Start
- Reset that only works once the cause is cleared (door closed, e-stop released)

## Tools
Ladder logic, Siemens S7-1200 (simulated), Virtuino Circuits

## I/O list
| Address | Name | Description |
|---|---|---|
| %I0.0 | S0 | Stop (wired normally closed) |
| %I0.1 | S1 | Start |
| %I0.2 | F2 | Door closed / safety contact |
| %I0.3 | S3 | E-stop (wired normally closed) |
| %I0.4 | S4 | Reset |
| %Q0.0 | K1 | Cycle running |
| %Q0.1 | H1 | Running lamp |
| %Q0.2 / .3 / .4 | | HEAT / HOLD / VENT phase outputs |
| %Q0.5 | | 3-cycle counter output |
| %Q0.7 | | Alarm |
| %M1.0 | FAULT | Latched fault |
| %M1.1 | SAFE-TO-RESET | Reset allowed |
| %M1.2 | K1-LAST-SCAN | K1 state from previous scan |

## How it works
1. **Start/stop:** S1 starts the cycle, and K1's own contact holds it on (seal-in). S0, the door, and the e-stop all break the rung.
2. **Sequence:** T1 starts with K1, T2 starts when T1 finishes, T3 starts when T2 finishes. Each phase output is on between one timer finishing and the next.
3. **Finish:** when T3 finishes, K1 drops and the timers reset. The counter adds one.
4. **Faults:** a latch turns on if the cycle was running and the door opens, or the e-stop is pressed. It stays on until Reset is pressed with the cause cleared.

## Testing
| Test | Result |
|---|---|
| Normal cycle runs HEAT, HOLD, VENT, then stops | Pass |
| E-stop mid-cycle stops everything and latches the alarm | Pass |
| Reset ignored while the e-stop is still pressed | Pass |
| Door opened mid-cycle latches a fault | Pass |
| Start blocked while the fault is active | Pass |
