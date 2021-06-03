# Live-Code

This pro synth allows you to write your own shader code! If you're not familiar with shaders, [https://thebookofshaders.com/](https://thebookofshaders.com/) is a great place to start.

![Live-Code](https://github.com/noisedeck/noisedeck-docs/blob/main/examples/live-code.gif)

You can use these built-in uniforms:

* time - a float value for time
* seed - a random float between 0 and 100
* resolution - a float vec2 containing the width and height of the canvas
* f1 - a float between 1 and 100 controlled by a slider
* f2 - a float between 1 and 100 controlled by a slider
* f3 - a float between 1 and 100 controlled by a slider

After editing your shader code, use the green Run button to update the module. If there's an error in your code, the editor text will turn red.
If you get really stuck, you can load a preset or reset the module.

Once you get your code in a good place, you can save the shader as a preset.

## Settings
* Load Preset - Loads a shader preset
* Save Preset - Saves the current code as a preset with the specified name
* Code - Toggles visibility of the code editor
* f1 - Sets the value of uniform f1
* f2 - Sets the value of uniform f2
* f3 - Sets the value of uniform f3

## Additional Settings

This module has additional settings under the &#8803; menu.
* Seed - sets the seed that is used to randomize the noise