# Feedback Mixer

The Feedback Mixer pro mixer module reads in and manipulates the previous frame's output. This effect accumulates over time, creating an "echoing" series of frames which can be used for zoom or blur type effects.

![Feedback Mixer](https://github.com/noisedeck/noisedeck-docs/blob/main/examples/feedback-mixer.gif)

## Settings

Since feedback is applied again and again as frames accumulate, a small change to any of these values can be significant.

Likewise, synth and post-processing settings become very sensitive when using feedback. Finding the sweet spot for your composition may take more fiddling than usual. Make small changes!

* Mix A->B - mixes noise A with noise B
* Feedback - sets the intensity of the feedback
* Scale - makes the feedback zoom in or out across frames
* Rotate - rotates the feedback across frames