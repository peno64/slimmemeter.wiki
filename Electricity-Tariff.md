I have a double electricity tariff. During the evening/night and in the weekend, electricity is cheaper than during the day.<br>
It's called Day and Night tariff or better Normal and Low.<br>
The electronic meter also reports this information and it can also be returned by slimmemeter.<br>
The yaml configuration file must be adapted for this:<br>
<br>
text_sensor:<br>
&nbsp;&nbsp;&#45; platform: dsmr<br>
&nbsp;&nbsp;&nbsp;&nbsp;electricity_tariff:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: "Electricity Tariff"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;filters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#45; map:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#45; 0001 &#45;&gt; Normal<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#45; 0002 &#45;&gt; Low<br>
