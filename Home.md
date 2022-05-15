# Control to Software Interface
## Wheel Function to CAN ID
| Drive Steer | D | D | D | D | S | S | S | S |
| ----------- | --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- | 
| Left Right | L| L | R | R | L | L | R | R |
| Front Back | F| B| F| B| F| B| F| B|
| CAN ID | 0| 1| 2 | 3 | 4 |5 | 6 | 7|

## West Coast Shifter Pneumatics
| PCM CAN ID | 0|
| ------------- | ------------- |
| Right Solenoid ID | 0 |
| Left Solenoid ID | 1|

# Interfaces
## Drive Base 
| Description | Connector | Type | Direction | # wires | Size| Remote End | Total Wires | Total Connections | Pins connector |
| ----------- | --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- | 
| Battery Power| SB50 | Power | Out | 2 | 6 | Power Board | 2 | 1 | 2 |
| Motors (4-8) | [PP45](https://powerwerx.com/anderson-powerpole-connectors-45amp-unassembled) | Power | In | 2 | 12 | Power Board | 16 | 8 | 2 |
| Quad Encoder (4) | [Dupont](https://experience.molex.com/solutions/first-robotics) | Signal | Out | 4 | 22 | Power Board | 16 | 4 | 4 |
| CAN Bus | DuPont | Signal | In | 2 | 22 | Power Board | 2 | 1 |  | 2 |
| PCM | 3M Link | Power | In | 2 | 18 | Power Board | 2 | 1 | 2 |