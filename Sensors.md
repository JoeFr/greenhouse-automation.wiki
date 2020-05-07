The table below shows a list of sensors that can be used with the nodes to feed data to the hub.

Currently the following sensors have been implemented:
* DHT21
* Dallas temp


| Name               | Type       | Library | Dependencies | Pins                 | Status | Notes                                                                                              |
|--------------------|------------|---------|--------------|----------------------|--------|----------------------------------------------------------------------------------------------------|
| DHT21 Temp & Humid | AM2301     |         |              | Digital pin          |        | Measure temperature and humidity                                                                   |
| Dallas Temperature | DS18B20    |         |              | One Bus pin          |        | Measures the temperature, in waterproof casing                                                     |
| LDR Light          |            |         |              | Analog pin           |        | Measures the amount of light coming through, can decide if lights go on or if it's an overcast day |
| UV Intensity       | CJMCU-6075 |         |              | SCL SDA              |        | Measures solar UV light intensity                                                                  |
| PIR Motion         |            |         |              | Digital pin          |        | Notifies when something moves in front                                                             |
| Float (liquid)     |            |         |              | Digital pin          |        | Notifies when liquid level reaches a certain point                                                 |
| Reed Switch        |            |         |              | Digital pin          |        | Notifies when switch (window/door) is open                                                         |
| Ultrasonic         | HC-SR04    |         |              | Trigger pin Echo pin |        | Determine the distance of an object                                                                |
| Rain Sensor        |            |         |              |                      |        |                                                                                                    |
| Wind Speed         |            |         |              |                      |        |                                                                                                    |
| Wind Direction     |            |         |              |                      |        |                                                                                                    |