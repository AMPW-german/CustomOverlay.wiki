The following variables are required:
* name: the text on the left side of the bargauge
* mode
* positionX
* positionY
* sizeX: relative size to the width
* sizeY: relative size to the height
* startColorR: the start color (left side) of the filled part
* startColorG
* startColorB
* startColorA
* endColorR: the end color (right side) of the filled part
* endColorG
* endColorB
* endColorA
* bgColorR: the color of the unfilled part
* bgColorG
* bgColorB
* bgColorA

The position, size and colors are normalized values so they range from 0 to 1

Availabel modes:
* resource: A resource will be displayed
  * the "resourceType" variable is requiered and must be set to the config name of the resource (not the display name)
* flightdata: One of the available flightdata informations will be displayed
  * the "source" variable must be set to a compatible type
  * the "maximum" variable must be set

Optional parameters:
* autoscale (only for flightdata): automatically increases the maximum if a value is above the current maximum
* multiplier: All of the resource and flightdata values for this instance will be multiplied with this value, default is 1.
  * It is intended to convert e.g. the speed from m/s to km/h

Maximum of 40 per overlay.