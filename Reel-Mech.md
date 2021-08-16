The reels are perhaps the most iconic part of the fruit machine. They consist of a lightweight plastic drum mounted on a stepper motor, onto which a band containing various designs is attached. Drums come in different diameters, and the bands may contain different numbers of symbols - typically betweeen 10 and 20. Lamps shine through the band to illuminate the symbol on which the reel stops (and, typically, also the symbols immediately above and below). A small plastic tab attached to the inside of the drum passes through a slotted opto-sensor at a particular point in the drum's revolution, which is used to calibrate the reel.
A single reel "mech" consists of the motor, drum, lamp holders, and opto-sensor, all mounted into a single assembly with a single harness. It is common for three or four mechs to be placed in a row in the main body of the machine, and sometimes a separate mech may be positioned elsewhere as a "feature reel".
| | |
| --- | --- |
| <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/ReelMech.jpg" height="240"/> | <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/ReelMechAssembly.jpg"  height="240"/>
| Single reel mech |Reel mech assembly |

# Wiring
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

| | | |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/CableHarness_1.jpg" height="240"/> | <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/CableHarness_2.jpg"  height="240"/> | <img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/CableHarness_3.jpg"  height="240"/> |
| Cable Harness (Tuppenny Nudger) | Cable Harness (Snakes & Ladders) | Cable Harness (Max-a-Million) |

<img src="https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineReels/Magic100_ReelInterface.jpg" width="240" />
