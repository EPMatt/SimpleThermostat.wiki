Here's a list of all the consts which are used by the library:
* ``TYPE_DHT11`` used to specify that a DHT11 sensor is attached to the thermostat
* ``TYPE_DHT22`` used to specify that a DHT22 sensor is attached to the thermostat
* ``TYPE_DS18B20`` used to specify that a DS18B20 sensor is attached to the thermostat
* ``ERROR_UNABLE_TO_READ_SENSOR`` returned by temperature and humidity getters when the sensor is unreacheable
* ``ERROR_UNSUPPORTED_OPERATION`` returnet by humidity getter when the sensor does not support humidity reading
* ``READ_DELAY`` each direct sensor reading is performed at minimum every ``READ_DELAY`` millis
* ``DHT11_PRECISION`` precision for DHT11 sensor, used to turn off thermostat when reaching the desired temperature
* ``DHT22_PRECISION``  precision for DHT22 sensor, used to turn off thermostat when reaching the desired temperature
* ``DS18B20_PRECISION``  precision for DS18B20 sensor, used to turn off thermostat when reaching the desired temperature