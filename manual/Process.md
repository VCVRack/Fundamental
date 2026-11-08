*Process* includes several functions for processing a CV signal over time.

The **S&H 1** sample-and-hold output memorizes and holds the IN voltage whenever a GATE trigger is received.
When another trigger is received, S&H 1 is reset to the new value, and its old value is set to **S&H 2**.
These two outputs operate as a 2-step *shift register*.

![VCV Process S&H 1](images/PROCESS_sh1.svg)

![VCV Process S&H 2](images/PROCESS_sh2.svg)

The **T&H** track-and-hold output holds the IN voltage when GATE is high and passes the IN voltage when GATE is low.

![VCV Process S&H 2](images/PROCESS_th.svg)

The **H&T** hold-and-track output is similar to T&H but holds the IN voltage when GATE is low and passes the IN voltage when GATE is high.

![VCV Process S&H 2](images/PROCESS_ht.svg)

A *slew limiter* prevents the rate of change of a signal from exceeding a certain rate.
The **SLEW** output slew-limits the IN signal according to the **SLEW** rate parameter in units of ms/V (milliseconds per volt).
When GATE is high, the SLEW output jumps to and follows the IN voltage.

![VCV Process S&H 2](images/PROCESS_slew.svg)

The **GLIDE** output is similar to the SLEW output, but its gate logic is inversed.
The IN signal is slew-limited only when the GATE is high.
Another subtle difference is that slew-limiting is enabled 1 ms after the GATE rises, to prevent a slightly late IN signal change from being slew-limited.

![VCV Process S&H 2](images/PROCESS_glide.svg)
