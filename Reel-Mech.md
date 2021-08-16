Wiring
The vast majority of reel mechanisms I've encountered have used the wiring convention as described in the Starpoint service manual:
![Starpoint Cable Harness](https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/Manuals/ReelMechCableHarness.jpg)

Here's some examples of this interface "in the wild":
| | | | |
| --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/PhoenixKnights_ReelInterface.jpg" width="240"> | <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/TuppennyNudger__ReelInterface.jpg" width="240"> | <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/SnakesAndLadders_ReelInterface.jpg" height="240"> | <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/Max-A-Million_ReelInterface.jpg" width="240"> |
| "Phoenix Knights" | "Tuppenny Nudger" | "Snakes & Ladders" <br/>(note optional LED between Opto-out and 5V) | "Max-a-Million" |

However, some caution needs to be exercised:
* Sometimes the two common stepper motor green wires are combined into a single pin (unused when driven by a stepper motor driver anyway)
* Stepper motors may operate on either 12V or 24V DC. The wiring remains the same, though the voltage supplied through the motor coils will need to be changed
* Lamps may either be wired in "sink" configuration (as above, where all lamps share a common 12V source, but individually grounded), or in "source" configuration (where all lamps share a common GND, but their anodes are individually switched to 12V, as below.
![Starpoint Cable Harness - Source](https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/Manuals/ReelMechCableHarness_Source.jpg)
* Sometimes even though the wiring at the mech may follow the convention above, a cable harness is then attached which remaps wires to different colours/positions....

<img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/Magic100_ReelInterface.jpg" width="240" />
