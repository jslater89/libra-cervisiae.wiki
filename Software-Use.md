# Initial Setup
## Select Temperature Sensors
Go to the temperature sensors page. Squeeze the wort temperature probe in your hand. Use the radio buttons to select the temperature sensor which responds as the wort sensor. Select the other sensor as the board sensor.

## Calibrate Scale
Go to the scale calibration page. With nothing on the scale, press the tare button to set the zero point.

Place a known mass on the scale. Enter the mass in the calibration box, wait for the reading to stabilize, then press the calibrate button.

### Temperature Compensation (Optional)
Place a known mass on the scale and average the raw output over an hour. Note the board temperature.

Leaving the same mass on the scale, move it to a colder environment. At least 10F/5C difference is ideal. Wait an hour to allow the load cells and temperature sensor to fully cool. Again, average the raw output over an hour. Note the board temperature.

Subtract the second temperature from the first to obtain the temperature delta. Subtract the second raw average from the first to obtain the weight delta.

Divide the weight delta by the temperature delta in degrees Fahrenheit to obtain the temperature compensation factor. Enter this number in the Temperature Compensation Factor field in the configuration page when the Libra Cervisiae is in hotspot mode. (Do not modify the Temperature Compensation Base field—this is automatically set to the temperature when the Libra Cervisiae was calibrated.)

## Weigh Equipment
After calibrating, place your fermentation vessel and airlock on the scale and leave it for half an hour. Coil the temperature probe on the scale so its weight is also accounted for. Press the equipment tare button.

# Usage