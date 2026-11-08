*VCV VCA Mix* is a simple 4-channel mixer with a voltage-controlled amplifier (VCA) on each channel, as well as the mixed output.

Each input **IN 1--4** is amplified by the **CV 1--4** signal (from 0--10V) if patched, and its level is adjusted with its corresponding fader.
The signal (post-VCA and post-fader) is then sent to each **CH 1--4** channel output.

After mixing all 4 channels, the mixed signal is amplified by the **CV** signal if patched, and its level is adjusted with the **MIX** knob.
The signal is then sent to the **MIX** output.

![VCV VCA Mix block diagram](images/VCAMIX.svg)

##### Settings

Right-click the panel to enable **"Exponential channel VCAs"** or **"Exponential mix VCA"** to use exponential response instead of linear response for all channel CV inputs or the mix CV input.
Exponential response behaves similarly to many hardware VCAs, while linear response is more mathematically straightforward.

![VCV VCA Mix response](images/VCA-VCAMIX_amp.svg)
