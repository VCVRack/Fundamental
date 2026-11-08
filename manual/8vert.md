*VCV 8vert* is utility module with 8 inputs, 8 attenuverters, and 8 outputs.
An *attenuverter* is an attenuator that can apply both positive and negative gain.

Each attenuverter can apply a gain ranging from -1 to 1.
In each knob's initial position at 12-o'clock, a gain of 0 is applied, resulting in a silent output signal.
Turned hard-right, the input signal passes through to the output without modification, and turned hard-left the input is inverted, flipping its value.

The top input of *VCV 8vert* is normalized to 10V, meaning that a constant 10V signal is used instead when no cable is patched.
All other inputs are normalized to the input above it, allowing inputs to "copy" their signal downward.

When no inputs are patched into a channel and all channels above it, these inputs are all effectively normalized to 10V.
This turns 8vert into a constant voltage generator with voltages set by each of the attenuverters from -10V to 10V.

If a cable is patched into the first input only, all channels below it receive the same signal and can attenuvert it independently based on each attenuverter's position.

![8vert block diagram](images/8VERT.svg)
