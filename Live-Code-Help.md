# Live Code Help

The live-code modules allow you to create simple synth, mixer, and post modules by editing shaders. If you're not familiar with shaders, [https://thebookofshaders.com/](https://thebookofshaders.com/) is a great place to start. 

## Limitations
These modules are a stopgap measure until we implement the planned feature of full user-created modules. As such, we are not planning to expend a lot of energy improving these modules or the code editor.

## Helpful Hints
Each live-code module has built-in uniforms for `time`, `resolution`, and random `seed`, plus at least one slider-controlled value (`f1` - `f7`).

You can map the uniform inputs (`f1` - `f7`), which are coded as float values between 0 - 100, to other float ranges or other types entirely.

```
// useful map function
float map(float value, float inMin, float inMax, float outMin, float outMax) {
  return outMin + (outMax - outMin) * (value - inMin) / (inMax - inMin);
}

// map f1 to the range -1 to 1
float val = map(f1, 0.0, 100.0, -1.0, 1.0);

// convert f1 to an integer
int val = int(f1);

// use f1 like a boolean
if (f1 < 50.0) {
    // do something
} else {
    // do something else
}
```
## Debugging
When your shader fails to compile, the text in the editor will turn red. You can see the error in your browser's developer console. Some common errors include missing semicolons, missing . in float values, and type mismatches. 