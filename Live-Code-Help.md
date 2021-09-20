# Live Code Help

The live-code modules allow you to create simple synth, mixer, and post modules by editing shaders. If you're not familiar with shaders, [https://thebookofshaders.com/](https://thebookofshaders.com/) is a great place to start. 

These modules are a stopgap measure until we implement the planned feature of full user-created modules. As such, we are not planning to expend a lot of energy improving them.

## Helpful Hints
You can map the uniform inputs (f1 - f7), which are coded as float values between 0 - 100, to other float ranges or other types entirely.

```
float map(float value, float inMin, float inMax, float outMin, float outMax) {
  return outMin + (outMax - outMin) * (value - inMin) / (inMax - inMin);
}

float val = map(f1, 0.0, 100.0, -1.0, 1.0);
```
