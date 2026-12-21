Invariants:
Barrier is lowered when train is crossing
No raised barrier when no train is present
Alarm before, during, and after the barrier is lowered (10 seconds before and after)

Approach events are never ignored
The barrier has enough time to lower if a train is sensed
The departure sensor will only trigger if the last train car has gone through (and it is safe to pass)
Trains on each track only run one direction
An approach signal will always precede a depart signal


For the given example fsm, if two trains arrive at the same time, the barrrier may raise before both have departed, meaning a train is present but the barrier is up.

| number | arms_down | alarm_on | northbound_present | southbound_present | north_approach | south_approach | north_depart | south_depart | ringing | safety_hazard |
| ------ | --------- | -------- | ------------------ | ------------------ | -------------- | -------------- | ------------ | ------------ | ------- | ------------- |
| 0      | 0         | 0        | 0                  | 0                  | 6              | 5              | —            | —            | —       | 0             |
| 1      | 0         | 0        | 0                  | 1                  | 7              | 5              | —            | 0            | —       | 1             |
| 2      | 0         | 0        | 1                  | 0                  | 6              | 7              | 0            | —            | —       | 1             |
| 3      | 0         | 0        | 1                  | 1                  | 7              | 7              | 1            | 2            | —       | 1             |
| 4      | 0         | 1        | 0                  | 0                  | 6              | 5              | —            | —            | 0       | 0             |
| 5      | 0         | 1        | 0                  | 1                  | 7              | 5              | —            | 4            | 13      | 0             |
| 6      | 0         | 1        | 1                  | 0                  | 6              | 7              | 4            | —            | 14      | 0             |
| 7      | 0         | 1        | 1                  | 1                  | 7              | 7              | 5            | 6            | 15      | 0             |
| 8      | 1         | 0        | 0                  | 0                  | 14             | 13             | —            | —            | —       | 1             |
| 9      | 1         | 0        | 0                  | 1                  | 15             | 13             | —            | 8            | —       | 1             |
| 10     | 1         | 0        | 1                  | 0                  | 14             | 15             | 8            | —            | —       | 1             |
| 11     | 1         | 0        | 1                  | 1                  | 15             | 15             | 9            | 10           | —       | 1             |
| 12     | 1         | 1        | 0                  | 0                  | 14             | 13             | —            | —            | 4       | 0             |
| 13     | 1         | 1        | 0                  | 1                  | 15             | 13             | —            | 4            | —       | 0             |
| 14     | 1         | 1        | 1                  | 0                  | 14             | 15             | 4            | —            | —       | 0             |
| 15     | 1         | 1        | 1                  | 1                  | 15             | 15             | 13           | 14           | —       | 0             |


number | invariant
16     | The barrier is always lowered when a train is present
17     | Trains only run one direction
18     | The barrier is always raised when a train is not present
19     | The alarm begins sounding when an arrival is sensed
20     | The alarm stops sounding when all trains have departed
21     | 10 seconds between alarm to lowering is enough time for the barrier to lower and the intersection to clear


My FSM is *almost* equivalent to the FSM I started with. I addded one transition between the two states.

