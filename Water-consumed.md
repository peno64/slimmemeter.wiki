Before ESPHome version 2023.7.0, slimmelezer did not show the water consumed send by the water meter. A hack was needed before that version to be able to show the water consumed. Following description will only work with ESPHome version 2023.7.0 or higher.

In the yaml configuration file the following must be put:

&nbsp;&nbsp;&nbsp;&nbsp;water_delivered:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: "Water Consumed"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unit_of_measurement: "m³"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;state_class: total_increasing<br>

[See](https://github.com/peno64/slimmemeter/blob/main/slimmelezer.yaml) for the complete yaml configuration file I use.

Generate the firmware and upload it ([See](https://github.com/peno64/slimmemeter/wiki/Create-new-firmware)).