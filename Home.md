# Analysis
Frankenbot 2022

## Define Requirements
* Build 4 different drivetrains for performance evaluation and training. Standardize drive frame size for reusable bumpers.  Make use of 1 set of controls that can easily be swapped among drive bases.

## Use Cases/Function Breakdown 
* Verbs: Train, evaluate, learn.
* Control systems:
  * Modularized control systems into two modules for ease configuration and placement among different drive base configurations.
  * Also, minimize number of connection interfaces between swappable items
  * Standardize connectors and locations on the modules and drive bases for ease of swapping

# Alternative Designs for Drive Train Configurations
![Drive Train Configurations](https://user-images.githubusercontent.com/6474117/168458785-f4a5cfb3-3dad-4f8f-a25e-2408e8c82434.png)

## Tank/West Coast
* Sizing for Bumpers = 
* Size of Spaces for the modules, subtract battery)

## Tank/West Coast With Shifter
* Sizing for Bumpers = 
* Size of Spaces for the modules = (two areas, subtract battery and pneumatics) (What about vertical mount?)

## [Holonomic](http://www.robotplatform.com/knowledge/Classification_of_Robots/Holonomic_and_Non-Holonomic_drive.html)/Swerve
* Sizing for Bumpers = 26" W by 34" L
* Size of Space for the modules = 26" W by 19" L

## [Holonomic](http://www.robotplatform.com/knowledge/Classification_of_Robots/Holonomic_and_Non-Holonomic_drive.html)/Mechanum
* Sizing for Bumpers = 
* Size of Space(s) for the modules = 

# Operator Interface
## Mapping of Functions to operator Console buttons and Joystick
* Need to assign shifter to OI.

# Software
## Subsystems
* List...

### Wheel Function to CAN ID
| Drive Steer | D | D | D | D | S | S | S | S |
| ----------- | --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- | 
| Left Right | L| L | R | R | L | L | R | R |
| Front Back | F| B| F| B| F| B| F| B|
| CAN ID | 1| 2 | 3 | 4 |5 | 6 | 7| 8|

NOTE: Should avoid using CAN ID of 0 for motor controllers. 
 
### West Coast Shifter Pneumatics
| PCM CAN ID | 0 |
| ------------- | ------------- |
| Right Solenoid ID | 0 |
| Left Solenoid ID | 1|

## Commands
* List...

# Control Systems
## Specifications
### Dimensions
* Module for power components = H W D
* Module for control components = H W D
* To Do for each base:
  * Identify where the connectors are on the power control and each drive base. 
  * The drive base will likely have permanently mounted wires to connect between the power and control modules
  * Need to make sure that the placement of connectors on the boards will work for all drive bases. Battery placement on drive base will drive the power module placement

## Parts Placement
* Power module internal component list:
  * PDP
  * Motor Controllers 
    * 4 ea Spark MAX
    * 4 ea VictorSPX
* Control module internal component list:
  * RoboRio
    * Gyro?
  * Radio
  * VRM
  * RSL
  * Microsoft Camera ?

* All Drive Bases Common:
  * Battery Holder
  * Motors
    * 4 Ea CIM for Tank, Tank w/ Shifter, Mechanum
    * Swerve:
       * Steer: 4 ???
       * Drive: 4 ???
  * Only on Shifter Base:
    * PCM
    * Compressor
    * Air Tank
    * Pressure Valve, pressure switch, regulator, stored pressure gauge, working pressure gauge
    * Solenoids (In shifter gear box)

## Control Signals and Power Map Tables

### Drive Base 
| Description | Connector | Type | Direction | # wires | Wire Size| Remote End | Total Wires | Total Connections | Pins/ connector |
| ----------- | --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- | 
| Battery Power| SB50 | Power | Out | 2 | 6 | Power Board | 2 | 1 | 2 |
| Motors (4-8) | [PP45](https://powerwerx.com/anderson-powerpole-connectors-45amp-unassembled) | Power | In | 2 | 12 | Power Module | 16 | 8 | 2 |
| Quad Encoder (4) | [Dupont](https://experience.molex.com/solutions/first-robotics) | Signal | Out | 4 | 22 | Control Module | 16 | 4 | 4 |
| CAN Bus to PCM | DuPont | Signal | In | 2 | 22 | Power Board | 2 | 1 | 2 |
| PCM Power| [3M Link 381 Series](https://multimedia.3m.com/mws/media/771371O/3mtm-link-connectors-2-position-3-2-1-disty.pdf?&fn=811%202Positio%20LinkDisty%20.pdf)| Power | In | 2 | 18 | Power Board | 2 | 1 | 2 |

### Power Module
| Description | Connector | Type | Direction | # wires | Wire Size| Remote End | Total Wires | Total Connections | Pins/ connector |
| ----------- | --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- | 
| Battery Power| SB50 | Power | In | 2 | 6 | Drive Base | 2 | 1 | 2 |
| Motor Power (4-8) | [PP45](https://powerwerx.com/anderson-powerpole-connectors-45amp-unassembled) | Power | Out | 2 | 12 | Drive Base | 16 | 8 | 2 |
| RoboRio Power| [3M Link 381 Series](https://multimedia.3m.com/mws/media/771371O/3mtm-link-connectors-2-position-3-2-1-disty.pdf?&fn=811%202Positio%20LinkDisty%20.pdf) 4 Pos w VRM | Power | Out | 2 | 18 | Control Module | 2 | 1 | 2 |
| VRM Power| 3M Link 4 Pos w RoboRio | Power | Out | 2 | 18 | Control Module | 2 | 1 | 2 |
| PCM Power| 3M Link  **2** Pos | Power | Out | 2 | 18 | Drive Base| 2 | 1 | 2 |
| CAN Bus (PDP and Motor controllers) | DuPont 3 pos | Signal | In | 2 | 22 | Control Module | 2 | 1 | 2 |

### Control Module
| Description | Connector | Type | Direction | # wires | Wire Size| Remote End | Total Wires | Total Connections | Pins/ connector |
| ----------- | --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- | 
| RoboRio Power| 3M Link 4 Pos w VRM | Power | In  | 2 | 18 | Power Module | 2 | 1 | 2 |
| VRM Power| 3M Link 4 Pos w RoboRio | Power | In  | 2 | 18 | Power Module | 2 | 1 | 2 |
| CAN Bus (to PDP, Motor controllers & PCM) | DuPont 3 Pos | Signal | Out | 2 | 22 | Power Module | 2 | 1 | 2 |
| Quad Encoder (4) | [Dupont 8 Pos x 2?](https://experience.molex.com/solutions/first-robotics) | Signal | In  | 4 | 22 | Drive Base | 16 | 4 | 4 |

## Interfaces Schematic
Create graphical representation of the above tables.

## Signals Schematic
TBD Later, When it is done it should be the internal schematic

## Power Schematic
TBD Later, When it is done it should be the internal schematic
## Pneumatic Schematic
TBD Later, When it is done it should be the internal schematic