# Mingler

The Mingler mixer module offers basic controls for mixing Noisedeck's two noise sources. The mixer features various shapes and noise functions for controlling the blending behavior.

![Mingler](https://github.com/noisedeck/noisedeck-docs/blob/main/examples/mingler.gif)

## Settings
* Offset - selects the shape of the blending function
* Power - sets the intensity of the blending function
* Scale - makes the blending function larger or smaller
* Mix - mixes noise a with noise b

For the mix setting, a value of -100 outputs 100% noise a.  
A value of 100 outputs 100% noise b, and a value of 0 outputs a mix of 50% of each noise.

## Additional Settings

This module has additional settings under the &#8803; menu.
* Seed - sets or randomizes the seed that is used to randomize the noise
* Wrap - if enabled, Noisedeck will try to make the edges of the image wrap around