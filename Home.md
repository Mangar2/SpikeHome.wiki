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

The keys can be found in NotifyTarget.h
