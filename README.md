# input-and-output-control-system-MCT423-assignment-
## Summary of the Arduino and ESP32 LED Projects

The work was done using the Wokwi online simulator to create and test different circuits involving an Arduino Uno, an ESP32, an LED, a push button, and resistors.

### 1\. Arduino Uno – LED Toggle Using a Push Button

Toggle LED with a single push button - Wokwi ESP32, STM32, Arduino Simulator

The first project used an Arduino Uno connected to an LED and a push button.

- The LED was connected to digital pin 13.
- The push button was connected to digital pin 7.
- The `pinMode()` function was used to configure the LED as an output and the button as an input using `INPUT_PULLUP`.
- The `digitalRead()` function was used to detect when the button was pressed.
- The program checked whether the button changed to the LOW state.
- Each time the button was pressed, the LED changed its state from ON to OFF or OFF to ON.

The variables `led_state` and `prev_pbtn_data` were used to remember the LED's previous state and the previous button reading.

### 2\. ESP32 – LED Control Using a Push Button

LED BUSHBUTTON - Wokwi ESP32, STM32, Arduino Simulation

The second project used an ESP32 board instead of the Arduino Uno.

- An LED was connected to GPIO pin 14.
- A push button was connected to GPIO pin 18.
- A resistor was included in the LED circuit to limit the current.
- The LED pin was configured as an output.
- The button pin was configured as an input using `INPUT_PULLUP`.
- The LED was initially switched OFF using `digitalWrite(ledjoe, LOW)`.

Inside the `loop()` function, the program continuously checked the button's state. When the button was pressed (LOW), the LED switched ON (HIGH). When the button was released, the LED switched OFF (LOW).

### 3\. Testing and Simulation

Both circuits were tested using Wokwi.

- The simulation was started to check whether the circuits were connected correctly.
- The push buttons were pressed to observe the LED responses.
- The Arduino Uno project demonstrated how a button can toggle an LED between ON and OFF.
- The ESP32 project demonstrated how a button can control an LED while it is pressed.

## Conclusion

These projects helped demonstrate the basic principles of microcontroller programming and electronic circuit connections. They showed how to configure digital pins, read input signals from push buttons, and control LEDs using output signals.

The projects also demonstrated the similarities and differences between programming an Arduino Uno and an ESP32. Overall, the exercises provided practical experience with `pinMode()`, `digitalRead()`, `digitalWrite()`, conditional statements (`if` and `else`), and variables in Arduino programming.
