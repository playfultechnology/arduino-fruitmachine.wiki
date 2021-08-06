The most common coin acceptor mechanisms I've encountered have been the Cashflow series from Mars Electronics International ("MEI"), such as the Cashflow 126.
These coin mechs operate at 12V, and use a 17-pin interface to the main control board. 
*  6 of the pins are inputs used to specify "inhibit" settings for which of the defined types of coins should be accepted by the mechanism.
*  6 pins are outputs that are pulsed whenever the corresponding allowed coin types are inserted.
*  The remanining pins are for power, ground, polarisation, and mode select.
There are additional interfaces which allow you to define a routing table as to how different coin types get routed to different outputs, and also a "training" mode which allows you to define new coin types or custom tokens. Fortunately, there is a fairly comprehensive manual, and it would be perfectly possible to recreate all functionality using a fairly simple Arduino sketch.

![Cashflow 126 Pinout](https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineCoinAcceptor/Coin%20Acceptor_bb.jpg)

However, coin mechanisms are, by definition, designed to be discriminatory and fairly precise - they have tight tolerances and err on the side of rejecting any coins inserted that do not meet exact expectations, as a measure to reduce fraud. 
In my case, however, I want the opposite behaviour - I just want to simulate the action of inserting any sort of coin/token into the slot and having that add a credit to the machine. I tried the "learn" mode to define a new token, but still found it rejecting more often than I wanted to. So, I settled for ditching the coin mechanism and coming up with a much simpler "coin counter" instead - a sensor positioned across the coin chute that simply registered each time a beam was broken by a coin passing through.

My original thought was to use a slotted opto-sensor (photo microsensor, whatever the heck they're called), just as used to detect the position of the reels, and here's my first version:
![](https://raw.githubusercontent.com/playfultechnology/arduino-fruitmachine/master/FruitMachineCoinAcceptor/Coin%20Counter_v1_bb.jpg)
Electronically, this worked absolutely great, but I'd need to figure out how to mount it so that coins always passed smooothly through the slot.
Then, I noticed an interesting feature on the y-chute (the channel that coins first pass through when they are pushed into the machine, before they drop into the acceptor mechanism) - there are holes on the sides that are the perfect size to house 5mm LEDs. I'm not sure if that's there intended purpose, but they seemed ideal to mount an IR LED on one side, and a photodiode on the other; so, that's what I did.
