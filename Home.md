#Welcome to the SpikeHome wiki!#

##Introduction##
The SpikeHome library is a major part of my home automation project. It allows to control a large amount of sensors and actors in different rooms with one Arduino. Additionally it supports to connect several Arduino and computers by a RS485 bus system using a token protocol.

##The library currently support:##
*Controlling binary switches (Anything that just switches on/off)
*Controlling Roller Shutters
*Water leak detection
*Open/Closed Window detection
*Movement detection
*Controlling lights
*Temperature
*Humidity
*Brightness
*Communication with a server

##Documentation of notification keys##
The library communication between objects (sensors, actors) and the pc is based on a key/value data exchange. Because space is limited key is an 8 Bit unsigned value and value is 16 Bit unsigned. The currently supported keys are documented here. If you use additional keys, please use values > 127 as the library will limit its keys to values <= 127 in future.

The constants defining the keys can be found in NotifyTarget.h

* a: Notifies the server about the current communication state of the token bases RS485 protocol. States are
documented in RS485State.h
* b: Notifies about brightness in percent.
* c: Notifies about clock changes. Will be reported every second
* d: Notifies about any value currently debugging.
* e: Notifies about read-errors of a device (DHT22)
* h: Notifies about humidity. Fixed point floating value. The first byte is the integer digit, the second byte is the decimal digit (0..99 => ,0 .. ,99)
* i: Notifies about a run out timer
* l: Notifies about light state. Sends the amount of seconds the light will be switched on. If a 0 is send the light is switched off
* m: Notifies about a move. Value = 1 on movement and Value = 0 on no movement
* n: Notifies about a move. Value = 1 on movement and Value = 0 on no movement. Used to distinguish movement detectors "m" type and "n" type
* o: Notifies about window state - value == 1 window is open, value == 0 window is closed
* p: Notifies about air pressure. The value must be multiplied by 2 to get the pressure
* r: Notifies about a read error of a device (currently only DHT22)
* s: Notifies about a system temperature. 't' is used for room temperature and 's' is used to measure internal temperatures to check system health
* t: Notifies about a room temperature. 
* v: Notifies about PWM output voltage dimming a light. Usually for debugging purposes
* w: Notifies about water 0 = no water 1..15 water (the higher the less resistance and thus the more water)
* z: Notifies about the space between heap and stack for the running sketch. Used for debugging
