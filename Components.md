**Arduino UNO R3**: receive, handle data from other sensors then print to the LCD screen and send data to the `cloud storage` (Thingspeak) and `MQTT`.

![arduino](https://user-images.githubusercontent.com/64480713/170073558-e21acfcb-a01d-4345-b18d-b72cbdeb9e49.png)

**ESP8266 WiFi Module**: is a self-contained SOC with an integrated TCP/IP protocol stack that can give any microcontroller access to your WiFi network

![wifi module](https://user-images.githubusercontent.com/64480713/170074058-fdd21f9c-f8ee-4377-8e82-46dc3cc732e3.png)

**Optical Dust Sensor PM2.5 GP2Y1010AU0F**: is used to measure **dust density** in the air. The infrared led and phototransistor diagonal inside the GP2Y1010AU0F allows it to detect reflected light from dust in the air, especially for very fine particles, like cigarette smoke. Data will be sent to the Arduino circuit.

![dust sensor](https://user-images.githubusercontent.com/64480713/170074221-c735b1ae-e075-4f9d-ab56-3976504794d3.png)

**MP135 Gas Sensor**: is for **air quality**. The conductivity of the sensor is affected by the concentration of the target gas. The higher the concentration is, the higher conductivity of the sensor gets. Data is sent to an Arduino circuit to calculate and then printed on an LCD screen whether the data is `Good` or `Bad`.

![gas sensor](https://user-images.githubusercontent.com/64480713/170074142-7c0a7066-323b-4455-b55b-379ecdfbed52.png)

**DHT 11 Humidity & Temperature Sensor**: is used to measure **temperature** and **humidity**. This sensor includes a resistive-type humidity measurement component and an NTC temperature measurement component, and connects to a high-performance 8-bit microcontroller, offering excellent quality, fast response, anti-interference ability, and cost-effectiveness.

![humidity and temperature sensor](https://user-images.githubusercontent.com/64480713/170074335-b8dc2505-ce5e-4e41-9dbd-bc3fc7a90c1e.png)

**LCD 2004 Screen**: After data is sent to Arduino, it will be calculated and printed to the LCD screen so the user can see it.

![LCD screen](https://user-images.githubusercontent.com/64480713/170074454-cbe1a469-c0ff-440c-85ba-a834a0346c7a.png)

**Led**: indicate whether the device is working or not.

![led](https://user-images.githubusercontent.com/64480713/170074665-ccd36d8e-4ce6-4909-9894-3b44902532c0.png)

**SFM-27 Electronic Buzzer Alarm**: sending alarms when data is critical.

![buzzer](https://user-images.githubusercontent.com/64480713/170074297-c2289de0-115c-4c01-8bc9-fb844c96b7de.png)

**MH-SR602 Infrared Motion Sensor Detector**: detect movements to wake up the LED screen.

![motion sensor](https://user-images.githubusercontent.com/64480713/170074534-55f4bb64-ce72-4a90-81ac-7957f682374e.png)