Welcome to the iRadioReceiver wiki!

iRadioReceiver is an attempt to stream audio online using 3rd Party Java lib or mpg123 util and also provide a browser-based remote control for the player. 

This is developed on a windows machine but targetted to work on Raspberry PI running on Raspbian. The backend runs on Java Sprint boot and the UI uses HTML5 and JS.

Online audio streams are taken from "Radio.Garden". Have hand picked a few stream URLs and put them into a resource text file named "stations.db". 

Tomcat hosts the service on the device. 

Installation
---------------
On the Raspberry PI running Raspbian
 -install mpg123
 -install apache tomcat
 -using tomcat's manager, upload .war (outcome of the codebase)