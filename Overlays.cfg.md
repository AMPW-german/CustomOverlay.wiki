This file contains all of the Layouts.

A layout is defined via a Layout node and it must contain the following variables:
* name
* colorR
* colorG
* colorB
* colorA

All colors are normalized values, so they range from 0 to 1 and not from 0 to 255.

A layout can contain other nodes for the elements but it must contain the variables above

The following flightdatas are available:
* none
* throttle
* airspeed
* mach
* speed
* horizontalSpeed
* orbitalSpeed
* altitude_asl
* altitude
* apoapsis
* periapsis
* currentG
* timeToAP
* timeToAPFormatted
* timeToPE
* timeToPEFormatted
* missionTime
* missionTimeFormatted
* heading