Visible Light Communication (VLC) is a way to transfer data using visible light. There are multiple application such as
* Data streaming
* Positioning

This example uses VLC basic principles to create a low performance simplex communication between two arduinos using only
* Two LED (either red, green, blue not white)
* A 1Mohm resistor
* A 120 ohm resistor

# Demo underlying concepts

## Emitter side

In VLC its not possible to just serialize the data to transfer and use each serial bit to drive a light source. Doing so would result in a variation of the light source that can be seen with the naked eye and even with fast transmitting speed. A simple way to encode the data bits that does not affect the perceived lighting is Manchester encoding of the bits. In Manchester encoding a bit is not represented as a steady state of the signal but with a variation. For example a bit with value one will be encoded by the signal going from the low state to the high state and a zero will be encoded by a signal going from the high state to the low state. For a light source this mean that if the light quantity averaged over a period of time will no vary over time (for a light source blinking faster than 25Hz, the eye acts as a low-pass filter that averaged the light quantity).

In this demo the data to send is a just serialized and Manchester encoded to drive the LED. As a consequence the LED appears to be ON all the time for the user. The data is sent with a symbol rate of ? which correspond to a bit rate of ?.

## Receiver side

The receiver in this demo is just composed of a LED wired between analog input 0 and ground. A parallel resistor of 1Mohm is added to the LED to avoid capturing noise on the analog input. Using a LED to receive light is possible. In this case the LED will generate a small current which in turn generate a voltage thanks to the LED serial resistor and the ADC input impedance. The interesting things is that the LED is very selective, meaning that a blue LED will only capture blue light (same for red and green). A white LED won't work as a white LED is just a blue LED with phosphor coating.

In this demo the voltage of the LED is captured by the ADC four time faster than the emitter rate. The voltage is averaged over time to compute a 
