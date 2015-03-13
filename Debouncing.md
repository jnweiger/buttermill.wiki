#summary Debouncing the signals from the windmills

## The problem with handling raw pulses from the windmill on the Butterfly

As mentioned on the Hardware wiki page, certain pins on the Butterfly are set to read/input and can either be read out in a continuous loop in main() or can trigger interrupts when a HIGH or LOW is detected on the pin. However, the fact that we are using a [Reed switch](http://en.wikipedia.org/wiki/Reed_switch) means that a certain amount of bouncing can be expected on the pin when the Reed switch is flipped. This bouncing has to be handled, either in software or in hardware. Otherwise each flipping of the Reed switch would trigger multiple pulses on the Butterfly, as the bouncing hops from 0v to the full 5v if not handled.

This graph shows considerable bouncing on the falling edge - i.e. when the contact is made

![falling_edge](https://github.com/jnweiger/buttermill/raw/master/images/falling_e.png)

This graph shows the (lack of) bouncing on the rising edge - i.e. when the contact is broken

![rising_edge](https://github.com/jnweiger/buttermill/raw/master/images/rising_e.png)



## Using a capacitor hooked up between ground and the input pin to reduce bouncing 

An effective method of debouncing the input signal from the windmills is to use a standard ceramic capacitor soldered between ground and the input pin. Given that a capacitor takes a certain time to charge, that the charge curve is predictable and that grounding the circuit will instantaneously discharge the capacitor, we can take advantage of this to ensure that the bouncing that does occur stays well below the threshold voltage where the Butterfly registers a flip. The following graph shows this clearly. Note how the time taken for the capacitor to fully charge (i.e. on the rising edge) is 600 - 700 ms - this is still orders of magnitude below the absolute minimum time that can occur between pulses (as measured during a theoretical 300km/h wind).

![falling_e_c](https://github.com/jnweiger/buttermill/raw/master/images/falling_e_w_3n9F.png)


![rising_edge_c](https://github.com/jnweiger/buttermill/raw/master/images/rising_e_w_3n9F.png)

Here's an example of how the capacitor could be connected

![capacitor](https://github.com/jnweiger/buttermill/raw/master/images/capacitor.jpg)

