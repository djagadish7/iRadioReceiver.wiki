Introduction to iRadioReceiver
------------------------------
**iRadioReceiver **is an attempt to receive online audio streams using 3rd Party Java lib or mpg123 util and also provide a browser-based remote control for the player. 

This is developed on a windows machine but targetted to work on Raspberry PI running on Raspbian. The backend runs on Java Sprint boot and the UI uses HTML5 & JS. CSS is a courtesy from HTML5 UP (https://html5up.net/)

Online audio streams are taken from "Radio.Garden" (https://radio.garden)
I have handpicked a few stream URLs and put them into a resource text file named "stations.db". 

Tomcat hosts the service on Pi. I use my mobile to select the station, play/stop, hop stations and change the volume.
The page can be accessed using the IP address of the Pi by being on the same network. 
For example- "http://192.168.1.10:8080/iRadio-0.1.0/" 

Installation
---------------
On the Raspberry PI running Raspbian
 -install mpg123 (https://en.wikipedia.org/wiki/Mpg123)
 -install apache tomcat (http://tomcat.apache.org/)
 -using tomcat's manager, upload .war (the outcome of the codebase).

Note - Make sure Raspberry has access to the internet ;)