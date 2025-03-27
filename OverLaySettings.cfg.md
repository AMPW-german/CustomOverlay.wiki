This file is used to configure the size of the UI

it can either be set with absolute values:
> UISizeX = 3440

> UISizeY = 256

This would create an overlay with a size of 3440x256 pixels

Or the size can be set as a percent of the resolution size:
> UIPercentX = 100

> UIPercentY = 20

With a resolution of 1920×1080 This would create an overlay with a size of 1920x216


The textsize multiplier is used to calculate the width of the text for the correct text alignment.<br>
It gets calculated for different resolution sizes so normally it shouldn't be neccessary to change it.