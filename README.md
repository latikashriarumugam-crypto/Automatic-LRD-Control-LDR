# Automatic-LRD-Control-LDR
Automatic light control using Arduino Uno and LDR
Automatic LED Control Using LDR Sensor

Aim

To develop an automatic lighting system using an LDR sensor and Arduino Uno.

Components Required

- Arduino Uno
- LDR sensor module
- LED
- 220Ω resistor
- Connecting wires

Working Principle

The LDR sensor detects the surrounding light intensity and sends an analog signal to the Arduino Uno.

The Arduino reads the sensor value and controls the LED according to the programmed threshold.

- When the environment is dark, the LED turns ON.
- When the environment is bright, the LED turns OFF.

Pin Connections

Component| Arduino Pin
LDR VCC| 5V
LDR GND| GND
LDR AO| A0
LED| D9 through 220Ω resistor
LED other terminal| GND

Software Used

- Wokwi Simulator
- Arduino C/C++

Sampling Interval

500 milliseconds.

Expected Output

The LED automatically switches ON in darkness and OFF in bright light.

Simulation

Wokwi Project Link: [https://wokwi.com/projects/484390030164372481]

Conclusion

The automatic LED control system was successfully simulated using Arduino Uno and an LDR sensor.
