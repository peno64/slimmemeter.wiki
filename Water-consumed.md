Unfortunately, slimmelezer does not show the water consumed send by the water meter.
This is probably because slimmemeter is developed in the Netherlands and they don't have a digital water meter and aparantly there are no plans for it in the near future. However, in Belgium we do have it and the data is send by the digital meter to slimmelezer but it does not show it. This is confirmed by looking at the raw data that the digital meter is sending. [See](https://github.com/peno64/slimmemeter/wiki/Reading-the-raw-data-of-the-digital-meter) 

During the process of creating new firmware ([See](https://github.com/peno64/slimmemeter/wiki/Create-new-firmware)), the ESP code is put on your computer.
It's in .esphome\build\slimmelezer\.piolibdeps\slimmelezer\Dsmr\src\dsmr next to your yaml configuration file.

In fields.h for example it can be seen that there is code for water. Especially it can be seen that there is a water_delivered entry just like there is a gas_delivered for gas. So you would expect that the yaml configuration file would also accept a water_delivered entry under sensor just like it accepts gas_delivered but unfortunately it doesn't. It's also not described in [https://esphome.io/components/sensor/dsmr.html](https://esphome.io/components/sensor/dsmr.html)
And indeed in the code I do see missing parts for it, but even after adding them, water_delivered is not accepted when the firmware is created. It says that water_delivered in the yaml configuration file is not supported.
I really don't understand why this is and I looked quite some time for it, but unfortunately, I cannot make it work.

But...

Looking at [https://esphome.io/components/sensor/dsmr.html](https://esphome.io/components/sensor/dsmr.html) there is also energy_delivered_lux:

Luxembourg
* energy_delivered_lux (Optional): Energy Consumed Luxembourg
   * name (Required, string): The name for the energy_delivered_lux sensor.
   * id (Optional, [ID](https://esphome.io/guides/configuration-types.html#config-id)): Set the ID of this sensor for use in lambdas.
   * All other options from [Sensor](https://esphome.io/components/sensor/index.html#config-sensor).

Now I live in Belgium and I have no plans at all to move to Luxemburg so what I did was the following.

In fields.h there is:

`    /* Last 5-minute Meter reading in 0,001 m3 and capture time`

` * (Note: 4.x spec has "hourly meter reading") */`

`    DEFINE_FIELD(water_delivered, TimestampedFixedValue, ObisId(0, WATER_MBUS_ID, 24, 2, 1), TimestampedFixedField,`

`                 units::m3, units::dm3);`

And there is:

`    /* Meter Reading electricity delivered to client (Special for Lux) in 0,001 kWh */`

`    DEFINE_FIELD(energy_delivered_lux, FixedValue, ObisId(1, 0, 1, 8, 0), FixedField, units::kWh, units::Wh);`

Since I never going to use this energy_delivered_lux entry I changed it  to:

`    DEFINE_FIELD(energy_delivered_lux, TimestampedFixedValue, ObisId(0, WATER_MBUS_ID, 24, 2, 1), TimestampedFixedField, units::m3, units::dm3);`

So the definition for water_delivered I take over in energy_delivered_lux and then in the yaml configuration file I add the following:

&nbsp;&nbsp;&nbsp;&nbsp;energy_delivered_lux:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: "Water Consumed"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unit_of_measurement: "mÂ³"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;state_class: total_increasing<br>

[See](https://github.com/peno64/slimmemeter/blob/main/slimmelezer.yaml) for the complete yaml configuration file I use.

Generate the firmware and upload it ([See](https://github.com/peno64/slimmemeter/wiki/Create-new-firmware)) and bang, there it is! Unbelievable, but true.

Note that sometimes, building the firmware also refreshes the files under .esphome\build\slimmelezer\.piolibdeps\slimmelezer\Dsmr\src\dsmr and then thte change in fields.h is lost.
So I created a batch file which automates the replacement in fields.h
After doing a first build of the firmware, I run the batch file and then build the firmware again and then it is kept.
The batch file is called fix.bat and can be found [here](https://github.com/peno64/slimmemeter)

Btw, I am using energy_delivered_lux which would be good for any country except Luxembourg but even that is not a big issue. People living there can use gas_delivered_be instead.