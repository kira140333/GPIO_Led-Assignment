STM32 GPIO LED Assignment

The assignment demonstrates GPIO driver development and GPIO interfacing using STM32 NUCLEO-F401RE board

Button controlled onboard LED toggle ( Task 1: Button-Controlled LEDConfigure the onboard user button to toggle the onboard user LED .Pressing the button turns the LED on if off, or off if on. LED state persists after button release. Expected behavior: Single button press toggles LED state reliably without flickering.)

Alternating external LED blinking (Task 2: Alternating External LED BlinkSelect two GPIO pins as outputs (e.g., PA6 and PA7, or any available except onboard ones) and connect external LEDs.Blink the two LEDs alternately (one on while the other is off).Use a 500ms period per LED (250ms on, 250ms off each).Run this continuously in the main loop. Expected behavior: LEDs blink out of phase, creating a smooth alternating pattern)

Components Used
STM32 Nucleo-F401RE, LED's, resistors, Wires, Breadboard

PIN MAPPING
GPIO PIN         Function
 PA5           Onboard LED
 PC13          Onboard User Button
 PA6           External LED1
 PA7           External LED2

 TASK 1: Button controlled LED Toggle
The onboard user button (PC13) is used to toggle the onbaord LED (PA5)

Pressing the button turns the LED ON if OFF
Pressing the button turns the LED OFF if ON
LED state remains after button release

 TASK 2:Alternating LED blink
Two external LEDs connected to PA6 and PA7 blink alternately

LED 1 ON -> LED2 OFF
LED1 OFF -> LED2 ON
A delay function is used

LED Wiring
PA6 -> 220 ohm resistor -> LED1 anode
PA6 -> 220 ohm resistor -> LED2 anode
Both LED cathode are connected to GND

Driver API 's Used
GPIO_PeriClockControl()
GPIO_Init()
GPIO_ReadFromInputPin()
GPIO_WriteToOutputPin()

Observations
Onboard LED toggles successfully using onboard user button
External LEDs blink alternately
GPIO driver functions successfully control GPIO peripherals


