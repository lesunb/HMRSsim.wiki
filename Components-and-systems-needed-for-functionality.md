## Components and systems needed for functionality

### Navigation using Path
| Components |
| :--------: |
| _In the robot:_ type: robot, speed: float_number, movable: true         |
| _In the path:_ type: path                                               |
| **Systems**       |
| PathProcessor     |
| MovementProcessor |

### Navigation using GotoPos event
| Components |
| :--------: |
| _In the robot:_ type: robot, speed: float_number, movable: true         |
| _In the path:_ type: path                                               |
| **Systems**       |
| PathProcessor     |
| MovementProcessor |
| **DES Systems**          |
| (gotoProcessor.process,) |