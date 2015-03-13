#summary Hardware acquired, built and used

## Introduction

As this is fundamentally a hardware project, a number of hardware components are needed
in order to get up and running. This page tries to collect any hardware bought or otherwise
acquired.

## At least one Anemometer

![](https://github.com/jnweiger/buttermill/blob/master/images/Anemometer_800x530.jpg)
In order to measure wind speed at at least one height (the more, the better) on the mast, you are going to
need at least one gadget to measure wind speed. Officially, this is called an [aneometer](http://en.wikipedia.org/wiki/Anemometer).
You can buy these from companies like [http://www.speedofthewind.com] and [Vortex](http://www.inspeed.com Vortex). Some anemometers incorporate
a wind vane so that wind direction can also be measured.

When starting the Buttermill project, we didn't have immediate access to an anemometer. But going on the datasheets available from the
commercial anemometer suppliers, it was possible to see that they were using a Sigma bicyle computer to read the data coming from the
anemometers. So we picked up a similar Sigma BC1200 bike computer and removed the spoke magnet, the fork receiver and the cradle. The interesting
parts here are the spoke magnet and the fork receiver. The spoke magnet is simply a magnet which is normally attached to the spoke of a bicylce.
The fork receiver contains a [Reed switch](http://en.wikipedia.org/wiki/Reed_switch Reed switch) which is closed when the magnet comes into close proximity 
(which it does once every revolution of the wheel). The Reed switch completes a circuit when the magnet passes by.
![](https://github.com/jnweiger/buttermill/blob/master/images/Sigma_BC1200_Computer_Explained_800x600.jpg)

## The Atmel AVR Butterfly (obviously)
You've guessed it - you're going to need the Butterfly evaluation board from Atmel. This is a quite old board and you may have trouble finding it. I got one for EUR 20 at [Elpro (Germany)](http://www.elpro.org). This is a blurry picture of the Butterfly, with pin connectors soldered to PortB and the JTAG port.
![](https://github.com/jnweiger/buttermill/blob/master/images/butterfly_blurry_800x540.jpg)

Here are the segments of the Butterfly LCD

[http://www.dwelch.com/avr/lcdglass.png]

This is the register showing how the segments in the LCD are addressed:

[http://www.dwelch.com/avr/lcdseg.png]
