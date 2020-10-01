Welcome to the DIY-Guitar-Stomp-Pedal-Arduino-Pro-Micro-with-Amplitube-4- wiki!

## Parts List:

* 5x Off(On) Momentary Push Button Foot Switch SPST

* 1x Pro Micro Arduino Compatible Board

* 1x Project Box (Aluminum Metal Case 147mm x 40mm x 180mm)

* 1x Mini USB 2.0 5 Pin A Female to Micro B Male Cable Converter Adapter

* 1x 24 Pin RoHS PCB IC Socket DIL/DIP 24 0.6" 

* Small Piece of Project\Vero Board

## Software:

Arduino IDE Programmer App

MidiUSB.h Library v1.0.4

## Useful Docs:

https://www.arduino.cc/en/Tutorial/MidiDevice

https://www.arduino.cc/en/Reference/MIDIUSB

https://github.com/tttapa/tttapa.github.io/tree/master/PDF

## Code Notes

.ino Code uses two midi commands - "Program Change" and "Control Change"

Program change is for selecting Amplitube4 Presets:

`midiEventPacket_t event = {0x0C, 0xC0 | channel, program, 0};`

Control Change is for Amplitube4 Global Controls:

`midiEventPacket_t event = {0x0B, 0xB0 | channel, control, value};`

Control Changes requires the midi channel and the a value

I'm using value 10 for "Preset Next" and value 9 for "Preset Previous"

### To Configure Amplitube4 CC's:

* Select the Midi receive Channel 1 (0 in the Arduino code) & the required Control, followed by clicking "Learn". 

* Press the foot switch. The Midi LED on screen should flash, and the Control Parameter should then be populated with the programmed value output by the Pro Micro


### To Configure the Amplitube4 PC's

* Set the Midi receive channel to 1 (0 in the Arduino code)

* Populate programs 1 to 3 with a Preset. (0 to 2 in Arduino code)


![Simple Wirig](https://github.com/Skidude88/DIY-Guitar-Stomp-Pedal-Arduino-Pro-Micro-with-Amplitube-4/blob/main/img/Wiring.jpg)

![Finished Project](https://github.com/Skidude88/DIY-Guitar-Stomp-Pedal-Arduino-Pro-Micro-with-Amplitube-4/blob/main/img/Final%20s%20labeled.jpg)

