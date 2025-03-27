A text node must contain the following variables:
* text
* positionX
* positionY
* alignment: left, right or center
* fontsize
* mode

The position values are normalized values so they range from 0 to 1
the fontsize is a floating point number, e.g. 12.5 is a valid value

The following modes are available:
* none: Only the value of the text variable will be displayed
* resource: A resource will be displayed
  * the "resourceType" variable is requiered and must be set to the config name of the resource (not the display name)
* flightdata: One of the available flightdata informations will be displayed
  * the "source" variable must be set to a compatible type

Optional variables:
* decimals: How many decimals should be displayed for the values, default is 0
* multiplier: All of the resource and flightdata values for this instance will be multiplied with this value, default is 1.
  * It is intended to convert e.g. the speed from m/s to km/h
