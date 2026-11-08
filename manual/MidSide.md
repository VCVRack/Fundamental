*VCV Mid/Side* converts L/R stereo signals to M/S stereo signals and vice-versa.

Typically, stereo signals contain a left and right channel, representing the signals played by the left and right speakers.
An alternative method is to use a "mid" (middle) channel, representing the signal if it was converted to mono, and a "side" channel, representing the amount of left/right bias.
In other words, the mid channel is the sum of the left and right channels, and the side channel is their difference.

The **WIDTH** knob and CV input increases or decreases the stereo width during encoding or decoding.
This is done by simply applying a gain to the side channel.

The inputs of the decoder are normalized to the encoder's outputs, so you can use *Mid/Side* as an L/R stereo widener.
Patch a L/R signal into the encoder's inputs, set WIDTH on either section, and use the L/R signal on the decoder's output.

The formulas for each output are
```
M = (L + R) / 2
S = (L - R) / 2 * WIDTH
L = M + S * WIDTH
R = M - S * WIDTH
```

#### Starter tips

Mid/side stereo is useful for a number of reasons, such as processing the mid/side channels in separate ways to create symmetrical stereo effects.
For example, you can use a mono reverb on the mid channel to apply a bit of reverb to the center of a stereo signal while still roughly preserving stereo image.
It's not perfect, but it's better than mono---try it!

#### Expert tips

A mid/side stereo microphone setup can produce mid/side signals directly by using a cardioid or omnidirectional microphone for the mid channel and a figure-8 microphone for the side channel.
After calibrating the microphone levels or by adjusting the WIDTH knob to taste, *VCV Mid/Side* can decode these channels into left/right stereo.
To reverse the stereo image, you can either invert the polarity of the side channel or just swap the left/right channels.
