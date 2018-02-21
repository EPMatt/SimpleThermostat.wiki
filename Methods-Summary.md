# Methods Summary
This section lists and describes all the public methods in the library with their prototype, required parameters and return value.

*  ``SimpleThermostat::SimpleThermostat(unsigned short coolingPin, unsigned short heatingPin, unsigned short sensorPin,int type)``
   * **Description**:  Constructor for a thermostat object
   * **Parameters**:
     * ``coolingPin`` the pin number to control the cooling device
     * ``heatingPin`` the pin number to control the heating device
     * ``sensorPin`` the pin the temperature sensor is attached to
     * ``type`` temperature sensor type, currently supported sensors are DHT11, DHT22 and DS18B20
   * **Return value**: none
*  ``float SimpleThermostat::getCurrentTemp()``
   * **Description**:  get current temperature read from the attached sensor
   * **Parameters**: none
   * **Return value**: current temperature or ``ERROR_UNABLE_TO_READ_SENSOR`` if the sensor is disconnected or unresponding
*  ``float SimpleThermostat::getCurrentHum()``
   * **Description**:  get current humidity read from the attached sensor
   * **Parameters**: none
   * **Return value**: current humidity % or ``ERROR_UNABLE_TO_READ_SENSOR`` if the sensor is disconnected or unresponding or ``ERROR_UNSUPPORTED_OPERATION`` if the sensor does not support humidity reading
*  ``float SimpleThermostat::getTemp()``
   * **Description**:  get optimal temperature
   * **Parameters**: none
   * **Return value**: thermostat optimal temperature
*  ``float SimpleThermostat::getUpperThreesold()``
   * **Description**:  get temperature upper threesold. Upper threesold is used to activate the cooling device. (see handle() method)
   * **Parameters**: none
   * **Return value**: the temperature upper threesold
*  ``float SimpleThermostat::getLowerThreesold()``
   * **Description**:  get temperature lowerthreesold. Lowerthreesold is used to activate the heating device. (see handle() method)
   * **Parameters**: none
   * **Return value**: the temperature lower threesold
*  ``SimpleThermostat::setTemp(float temp)``
   * **Description**:  Set desired temperature for the thermostat. This is the temperature which the system will try to reach balancing heating and cooling devices.
   * **Parameters**:
     * ``temp`` the new desired temperature
   * **Return value**: none
*  ``void SimpleThermostat::setUpperThreesold(unsigned float threesold)``
   * **Description**:  set temperature upper threesold. Upper threesold is used to activate the cooling device. (see handle() method)
   * **Parameters**:
     * ``threesold`` the new upper threesold
   * **Return value**: none
*  ``void SimpleThermostat::setLowerThreesold(unsigned float threesold)``
   * **Description**:  set temperature lower threesold. Lower threesold is used to activate the heating device. (see handle() method)
   * **Parameters**:
     * ``threesold`` the new lower threesold
   * **Return value**: none
*  ``unsigned short SimpleThermostat::getSensorPin()``
   * **Description**:  get temperature sensor pin
   * **Parameters**: none
   * **Return value**: the Arduino pin number the  thermostat sensor is attached to
*  ``unsigned short SimpleThermostat::getCoolingPin()``
   * **Description**:  get cooling device pin
   * **Parameters**: none
   * **Return value**: the Arduino pin number the thermostat cooling device should be attached to
*  ``unsigned short SimpleThermostat::getHeatingPin()``
   * **Description**:  get heating device pin
   * **Parameters**: none
   * **Return value**: the Arduino pin number the thermostat heating device should be attached to
*  ``void SimpleThermostat::handle()``
   * **Description**: Read current temperature from the attached sensor and handle cooling and heating devices as it follow.
     * If the ``current temperature`` is higher than the ``desired temperature``+``upper threesold``, turn on the cooling device only.
     * If the ``current temperature`` is lower than the ``desired temperature``-``lower threesold``, turn on the heating device only.
     * If the ``current temperature`` is equal to the ``desired temperature`` (in limits of the sensor precision, of course) turn off heating and cooling devices.
     * If the sensor temperature sensor is unplugged or unresponding, turn off heating and cooling devices.
   * **Parameters**: none
   * **Return value**: none