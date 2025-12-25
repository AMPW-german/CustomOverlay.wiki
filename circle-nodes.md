The following variables are required:
* positionX
* positionY
* outerSize: the outer radius of the circle
* innerSize: the inner radius of the circle, can be set to 0 for a completly filled circle
* colorR
* colorG
* colorB
* colorA
* startDegree
* endDegree

The position, size and color are normalized values so they range from 0 to 1

the sizes are relativ to the Y-axis
startDegree and endDegree are both from 0-360°
startDegree must be smaller than endDegree
0° is down, 90° is left, ...

Optional parameters:
* mode, default is none
* multiplier: All of the resource and flightdata values for this instance will be multiplied with this value, default is 1.
  * It is intended to convert e.g. the speed from m/s to km/h

Availabel modes:
* resource: A resource will be displayed
  * the "resourceType" variable is requiered and must be set to the config name of the resource (not the display name)
* flightdata: One of the available flightdata informations will be displayed
  * the "source" variable must be set to a compatible type
  * the "maximum" variable must be set

Maximum of 100 per overlay (circlegauge has 2)