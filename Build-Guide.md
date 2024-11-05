# Build Guide

This step by step guide shall give anyone an insight on how the **utf-8 sampflified** is build. 
To make sure you know which part needs to be placed where and what resistor values etc. are needed take a look at the BOM.
When starting make sure you have a good working _soldering iron_, some _high quality solder_ and the _parts_ and _pcb_ lined up and ready to go. Your pcb should look like this:

![pcb](https://github.com/wgd-modular/utf-8-samplified/assets/39430842/f060cfca-89d2-4548-a6a2-d453d2ab800a)

### Resistors and diodes

Start by putting all resistors in their spot and solder them in. Then continue with the diodes paying attention to their orientation. The stripe on the diode must match with the silkscreen of the pcb. When finished with this step your pcb should look like this:


![resistors](https://github.com/wgd-modular/utf-8-samplified/assets/39430842/659554cc-f324-41d9-a51e-8f7f862a6073)

### Capacitors and OP-Amp

Follow up with the 3 100nF capacitors and the TL072 Op-Amp. Orientation does not matter for the 3 capacitor while it is important on the TL072. It is suggested to use a socket for the Op-Amp like shown in the picture. This makes it easy to swap out the TL072. Only solder in the socket now - do not place the TL072 yet.


![capacitors](https://github.com/wgd-modular/utf-8-samplified/assets/39430842/0b72c351-9835-4551-820d-b2f051da1d95)

### Headers and electrolytic capacitor


Turn your pcb around and sole in your 2x5 male header for the power connector, two 1x15 female headers that will hold your Arduino Nano in place. The female headers allow to swap the arduino quickly. Finish the backside with the electrolytic capacitor - again paying attention to the orientation.

![back](https://github.com/wgd-modular/utf-8-samplified/assets/39430842/a395a47b-5add-4dc0-851e-5e2406072697)

### Jacks and LEDs


Now it is time to solder in the parts going through the front panel. For that put all jacks and LEDs in their place. The long leg of each LED goes into the round pad while the shorter leg goes into the square pad - **don't** take this for granted on other builds this might be different. Now put the front panel on the module. Make sure everything lines up and all LEDs are going through the panel completely. Solder everything in place and your pcb should look like the following picture. Now go ahead and place your TL072 in the socket paying attention to its orientation so the notches line up - otherwise your module will look like it is working but you won't receive any output.

![jacks](https://github.com/wgd-modular/utf-8-samplified/assets/39430842/d5b789f8-9321-4e1c-8b8e-ff1addbc84cd)

### Arduino Nano


Place your Arduino nano on the back of you modules making sure the USB port faces in the right direction indicated by the silk screen of the pcb. Feel free to flash the Arduino with the firmware beforehand or do it now before trying out your freshly build module.

![nano](https://github.com/wgd-modular/utf-8-samplified/assets/39430842/485c572e-559e-4966-9048-50aa8f62fb63)



