#Welcome to the temperature_pi wiki!

##Install
There are several way to get the project data to your device (Raspberry Pi):
- you can download the master brunch (latest tested version)

 `wget https://github.com/DragonDope/temperature_pi/archive/master.zip`

 and unzip into the target folder

 `unzip master.zip`

 - or you download the [latest release](https://github.com/DragonDope/temperature_pi/releases/latest)

    and unzip it

    ` tar -zxf <release>`

   - or you clone this repository

     `git clone https://github.com/DragonDope/temperature_pi.git`



###Necessary tools
the following tools are necessary that the temperature_pi can be run:

- digitemp
- rrdtool
- python-rrdtool
- python-dev

They can be install by the `apt-get install <tool>`.

