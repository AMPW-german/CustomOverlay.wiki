The following variables are required:
* unitname: gets added behind the value in the middle, e.g. m/s for flight speed
* text: The text at the bottom of the gauge
* mode
* decimals: how many decimals should be displayed for the value
* positionX
* positionY
* size: size relativ to the Y-height
* colorR
* colorG
* colorB
* colorA

The position, size and color are normalized values so they range from 0 to 1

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