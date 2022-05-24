**Arduino UNO R3**: receive, handle data from other sensors then print to the LCD screen and send data to the `cloud storage` (Thingspeak) and `MQTT`.

**Optical Dust Sensor PM2.5 GP2Y1010AU0F**: is used to measure **dust density** in the air. The infrared led and phototransistor diagonal inside the GP2Y1010AU0F allows it to detect reflected light from dust in the air, especially for very fine particles, like cigarette smoke. Data will be sent to the Arduino circuit.

**MP135 Gas Sensor**: is for **air quality**. The conductivity of the sensor is affected by the concentration of the target gas. The higher the concentration is, the higher conductivity of the sensor gets. Data is sent to an Arduino circuit to calculate and then printed on an LCD screen whether the data is `Good` or `Bad`.

**DHT 11 Humidity & Temperature Sensor**: is used to measure **temperature** and **humidity**. This sensor includes a resistive-type humidity measurement component and an NTC temperature measurement component, and connects to a high-performance 8-bit microcontroller, offering excellent quality, fast response, anti-interference ability, and cost-effectiveness.

**LCD Screen**: After data is sent to Arduino, it will be calculated and printed to the LCD screen so the user can see it.

**Led**: indicate whether the device is working or not.

**SFM-27 Electronic Buzzer Alarm**: sending alarms when data is critical.

**MH-SR602 Infrared Motion Sensor Detector**: detect movements to wake up the LED screen.

