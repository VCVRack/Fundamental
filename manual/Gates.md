*Gates* includes several functions for processing and converting gate and trigger signals.

The **rising edge** and **falling edge** outputs produce a 1 ms trigger when the gate input signal rises and falls, respectively.

The **FLIP** and **FLOP** gate outputs alternate in state when a trigger is received.
FLIP is activated when the module is reset with a **RESET** trigger or button press.

The **GATE** output rises when a trigger is received and falls after the duration specified with the **LENGTH** knob.
This can be used to convert a trigger into a gate of a specified duration.
The gate can be deactivated immediately with a RESET trigger.

The **DLY** gate delay output records and delays the gate signal by LENGTH.
The recorded signal can be cleared with a RESET trigger.

![VCV Gates example](images/GATES.svg)
