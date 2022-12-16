As already stated before, slimmemeter uses [ESPHome](https://esphome.io/) to read the data from the digital meter.
ESPHome has an integration with many components and the configuration is done via a yaml configuration file.
For slimmemeter it is described [here](https://gathering.tweakers.net/forum/list_message/73659708#73659708) how to apply such a configuration file.
The page is in Dutch so here is the short description:

1) [Install Python and the commandline interface of ESPHome](https://esphome.io/guides/installing_esphome.html).
2) Create or download and modify if needed a yaml configuration file. I give some examples further on.
3) Execute the esphome-commandline to create new firmware: esphome compile "[path]\config.yaml".
4) Go via the browser to http://slimmelezer.local/ (doesn't always work) or to the ip adres of slimmemeter. The ip adres can be found in homeassistant. 
5) Upload under "OTA Update" the compiled firmware. It can be found in following subfolder starting from the yaml file:  .esphome\build\slimmelezer\.pioenvs\slimmelezer and callas firmware.bin.
6) Click on update and wait a bit. The ESP should restart now with this new configuration.

Instead of uploading this firmware via the browser (starting from item 4) there is another way. It happened to me that I got timeouts when trying to update via the browser and I could not update it anymore.

The other way is described [here](https://www.zuidwijk.com/how-to-flash-the-slimmelezer-by-usb/)
You do this on your computer where you have connected the slimmemeter via the usb port to an usb of your computer. Note that you first have to install a driver and then via device manager you can find out on which port you can access it.

(https://tweakers.net/gallery/33305/) op https://www.zuidwijk.com/slimmelezer-configuration/

