A "signal multiple" module copies one signal to several outputs, so a single audio/CV/gate source can be sent to multiple destinations.
*VCV Mult* is an 8-output multiple.

In VCV Rack, any number of cables can be stacked on a single output port with Ctrl-drag (Cmd-drag on Mac), so a multiple module is often unnecessary when creating patches in Rack.
However, *VCV Mult* is useful for a few purposes other than simply copying a signal:
- Easily accessing all cable plugs without needing to right-click on a stack of plugs.
- Transporting a signal to an area of the patch where many copies of the signal are needed. This prevents cluttering the screen with several long cables from the same output.
- Precisely replicating Eurorack patches where multiples are used.
- Adding 1 extra sample of latency to a signal chain. In VCV Rack, cables delay their signal by 1 sample, and certain timing-fragile patches may require delaying a signal by 2 or more samples.
