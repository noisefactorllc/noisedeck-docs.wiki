# Coalesce

The Coalesce mixer module combines the two noise sources using a variety of familiar filters. 

Alpha blend mode is a special mode meant to be used with modules with transparency, such as GIF Buddy, Glypho, and Pixy, to select which module is shown in front of the other.

![Coalesce](https://github.com/noisedeck/noisedeck-docs/blob/main/examples/coalesce.gif)

## Settings
* Mode - selects the blend mode
* Mix - mixes noise A with noise B
* Refract A to B (Pro only) - displaces noise A by B's brightness
* Refract B to A (Pro only) - displaces noise B by A's brightness

For the mix setting, a value of -100 outputs 100% noise a.  
A value of 100 outputs 100% noise b, and a value of 0 outputs a mix of 50% of each noise.

## Cloaking Device (Pro only)

The former Cloaking Device module has been integrated into Coalesce as the "Cloak" blend mode.