*CV Mix* combines up to 3 CV signals, or a fixed voltage offset, into a single CV signal that can control a single parameter of a module.

Each **-/+** level knob attenuverts its corresponding CV input by -100% to 100%.
The CV signals are then summed to the **MIX** output.

All inputs are normalized to 10V, so adjusting the level of an unpatched input adds a voltage of -10V to 10V to the output.

![VCV CV Mix block diagram](images/CVMIX.svg)

#### Starter tips

By leaving one input unpatched, you can attenuvert, sum, *and* offset 2 CV inputs.
Adjust the unused -/+ knob to set the offset applied to the output.

#### Expert tips

The MIX voltage can be summarized by the formula
```
MIX = CV1 * LEVEL1 + CV2 * LEVEL2 + CV3 * LEVEL3
```
If unpatched, `CV = 10V`.
