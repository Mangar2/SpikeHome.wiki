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

/**
 * Notifies the server about the current communication state of the token bases RS485 protocol. States are
 * documented in RS485State.h
 */
static const key_t STATE_NOTIFICATION           = 'a';

/**
 * Notifies about brightness in percent.
 */
static const key_t BRIGHTNESS_NOTIFICATION      = 'b';

/**
 * Notifies about clock changes. Will be reported every second
 */
static const key_t CLOCK_NOTIFICATION           = 'c';

/**
 * Notifies about any value currently debugging.
 */
static const key_t DEBUG_INFO_NOTIFICATION      = 'd';

/**
 * Notifies about read-errors of a device (DHT22)
 */
static const key_t RECEIVE_ERROR_NOTIFICATION   = 'e';

/**
 * Notifies about humidity. Fixed point floating value. The first byte is the integer digit, the second byte is the
 * decimal digit (0..99 => ,0 .. ,99)
 *
 */
static const key_t HUMIDITY_NOTIFICATION        = 'h';

/**
 * Notifies about a run out timer
 */
static const key_t TIMER_NOTIFICATION           = 'i';

/**
 * Notifies about light state. Sends the amount of seconds the light will be switched on. If a 0 is send the light
 * is switched off
 */
static const key_t LIGHT_ON_NOTIFICATION        = 'l';

/**
 * Notifies about a move. Value = 1 on movement and Value = 0 on no movement
 */
static const key_t MOVEMENT_NOTIFICATION        = 'm';

/**
 * Notifies about a move. Value = 1 on movement and Value = 0 on no movement. Used to distinguish movement detectors
 * "m" type and "n" type
 */
static const key_t ENTRY_MOVEMENT_NOTIFICATION  = 'n';

/**
 * Notifies about window state - value == 1 window is open, value == 0 window is closed
 */
static const key_t WINDOW_OPEN_NOTIFICATION     = 'o';

/**
 * Notifies about air pressure. The value must be multiplied by 2 to get the pressure
 */
static const key_t AIR_PRESSURE_NOTIFICATION    = 'p';

/**
 * Notifies about a read error of a device (currently only DHT22)
 */
static const key_t READ_ERROR_NOTIFICATION      = 'r';

/**
 * Notifies about a system temperature. 't' is used for room temperature and 's' is used to measure internal 
 * temperatures to check system helth
 */
static const key_t SYS_TEMPERATURE_NOTIFICATION = 's';

/**
 * Notifies about a room temperature. 't' is used for room temperature and 's' is used to measure internal 
 * temperatures to check system helth
 */
static const key_t TEMPERATURE_NOTIFICATION     = 't';

/**
 * Notifies about PWM output voltage dimming a light. Usually for debugging purpouses
 */
static const key_t LIGHT_VOLTAGE_NOTIFICATION   = 'v';

/**
 * Notifies about water 0 = no water 1..15 water (the higher the less resistance and thus the more water)
 */
static const key_t WATER_NOTIFICATION           = 'w';

/**
 * Notifies about the space between heap and stack for the running sketch. Used for debugging
 */
static const key_t MEM_LEFT_NOTIFICATION        = 'z';
