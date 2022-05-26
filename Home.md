## Introduction
We were inspired to use the board as an electricity market meter. In order to apply what we learned about scheduling, we thought of different real world processes that were split into non-real time and real time scheduling. Electricity markets proved to be a great example of a process that involves balancing between a non-real time system- battery storage- and a real time system- sending electricity to consumers. We used a scheduling policy to simulate a normal day for an electric meter to handle both consumer demand and battery charging. The concepts we used in depth were GPIO, interrupts, and scheduling. To simulate this project, we modeled houses with red and green LED's and controlled consumer demand with two push buttons.

***
## Design

**Materials:** To implement the *name of the project* we are going to be using various peripheral devices such as a photoresistor and two LEDs. The LED's will be from the FRDM-K64F board itself.

In real life, people have different energy needs. We will use different priorities for deadlines to simulate preserving energy in the dead-time between consumers' energy consumption, as different consumers would need different levels of energy consumption. During the dead-time between consumption, however, the peripheral photoresistor will be turned on and the green LED will be turned on to signify a charging battery under solar energy.

[This link points to the logic flow diagrams](https://imgur.com/a/wOxW3K4)

## Implementation

* The microprocessor code will ensure that the green LED will not get "triggered." Rather, it will stay on as a non real-time process until an interrupt is called to trigger the red LED.
* We would use a pushbutton GPIO to simultaneously turn on a photoresistor, and after a few milliseconds feed that to the microprocessor C program to process an interrupt. This interrupt will cause the green LED to switch off and in a short delay trigger the red LED.
* The red LED will be various constant inputs based on different needs. For example, a series of small red flashes would indicate a power consumption that is similar to using a room's lighting for minutes at a time. Longer, drawn out flashes of red would indicate a long standing power consumption. For the short flashes of red, we shall make sure that the battery does not turn on in between the flashes as electric grids do not waste power on switching between battery charging and usage so quickly (this actually conserves more energy in the long run). This means no need for interrupts at a certain threshold at which the time between flashes is too small.
* After a longer detected time between flashes (see above bullet point for rationale), an interrupt will be triggered from the microprocessor code and turn on the green LED as well as the photoresistor.
* This will continue for some time, until a couple of short red flashes and long red flashes appear. At a certain point, a full day or week (or frankly any duration that simulates a period of time that energy is regularly being consumed), the battery will shut down as solar energy is not always a guarantee, and the LED will stop communicating to the microprocessor code.



***



***
### Works Cited:

https://arxiv.org/pdf/2101.10151.pdf

https://www.power-eng.com/energy-storage/vistra-brings-texas-largest-battery-energy-storage-system-online/
