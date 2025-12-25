The following variables are required:
- path (relative to the dll file, GameData/CustomOverlay)
- positionX
- positionY
- size
- mode:
  - pitch
  - heading
  - none (used if no mode variable was found), has optional rotation parameter
  - rotationX/rotationY (deprecated), rotation relative to the equator of the body, not working correctly

Maximum of 10 per overlay.