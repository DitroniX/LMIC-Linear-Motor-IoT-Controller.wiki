Integrating **LMIC** into [Tasmota](https://tasmota.github.io/docs/), without any overally complicated setup, can be achieved with the below steps.

This is a basic working configuration.  I have not fully integrated a Light Meter, User Button, or monitored the error flag (which is my next 5 minute task!)...  

*Note: You do NOT need to have any Home Automation or Cloud setup to use the below Tasmota example.  It is completely standalone, although you can equally integrate into a Home Automation system, if you so wish,*

Future: As I use two linear motors on some of my horizontal panels (one at each end), for safety, I also plan to include something like a MPU-6050 Gyroscope/Accelerometer, to give me a 'Digital Spirit Level'.  Then if a motor ceases/jams, for example, the panels will effectively start to tilt/twist slightly and the motors will immediately STOP! (saving my panels) - well that's the theory - just need to do the code and I only have 36 hour days..   If you are only using a single linear motor on each panel, then it is not a real problem anyway.

_LMIC Solar Panels Test Setup Example_
![LMIC Solar Panels Test Setup](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Solar-Panels-Test-Setup-.png)



## Introduction

Let's assume you are using LMIC to control your Solar Panels.  The below configuration will automatically:
* Configure the GPIOs
* Configure the WebUI Switches for Up and Down.  Controlling the Linear Motor Outputs.
* Configure the Linear Motor Controller L6205 Enable Line, EN1.
* Configure the WebUI Switches for a predetermined period (~60s).  
* Set Automatic Timers to turn ON the Linear Motor(s) at 1300 and OFF at 1800.  
* Allow LMIC board to be self contained and unconnected to a broker/server, if required.

Switches

* Switch 1 = Down (Lower)
* Switch 2 = Up (Raise)
* Switch 3 = Disable (This switch is inverted, so Disable is OFF by default - Leave as is so that the motor Enable EN1 line is High by default)

## Safety Enable

The _Enable _line EN1 on the Linear Motor Controller (L6205), is also used for self protection and safety such as short circuit, over current, over temperature.  This is controlled via the on-board safety logic circuit.

Holding the _Enable_ HIGH will enable the inputs to control the device.  On an internal safety alert, the L6205 will be pull EN1 LOW - but it does not latch!.  

The SFLAG to GPIO15 should ideally be monitored and if it goes HIGH, then immediately latch in software and shut down the motor control (force Enable, OUT_1x and OUT_2x LOW.

## Bench Test Setup


_LMIC Bench Test Setup with Mini Linear Motor_
![LMIC Bench Test Setup with Mini Linear Motor](https://ditronix.net/wp-content/uploads/2023/04/LMIC-ESP8266-SDK-Board-Test-Setup-scaled.jpg)

## Getting Started

*  The first thing to do is **Flash a standard Tasmota firmware to the LMIC ESP8266**
	* A quick and reliable way to do this is using the Tasmota Web Installer which will connect to the LMIC board via USB
    *   [https://tasmota.github.io/install/](https://tasmota.github.io/install/)

![](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Tasmota-Web-Install-Firmware.png)

* You then have two options
	*  A: **Quick Setup. Restore Backup and Update Settings**
	    * [link to backup]
        * Tweak settings such as WiFi etc
    *  B: **Manual Setup**
	    * This in done in the [Tasmota Web Console (WebUI)](https://tasmota.github.io/docs/WebUI/)

![](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Tasmota-WebUI-Configuration-Menu.png)

## Quick Setup

A Tasmota configuration has been created and saved, using the WebUI backup.  Using this backup, you can restore it into your newly flashed Tasmota build.   

 - To restore the configuration, click:
	 - Configuration 
	 - Restore Configuration
		 - Select the downloaded file.
 - To setup your WiFi information, click:
	 - Configuration
	 - Configure WiFi
		 - Enter your SSID and Password

## Manual Configuration Setup

Once Tasmota is flashed to the LMIC ESP8266 board, you should be presented with the Tasmota WebUI.

Configuration information, and settings, are entered into the Tasmota WebUI Console.  Copy and paste the below highlighted text, as separate individual entries, or as one configuration using the backlog option.

![](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Tasmota-WebUI-Console.png)

**Disable power state saves**

	Backlog SetOption0 0; SetOption36 1

**Configure LMIC GPIO Template and Reboot**

	backlog template {"NAME":"LMIC","GPIO":[0,3200,7616,3232,640,608,1,1,224,225,1,258,160,4768],"FLAG":0,"BASE":18} ; module 0

The above will setup the below GPIO Configuration

![](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Tasmota-WebUI-Template-Parameters.png)

**Rename Web Buttons**

	webbutton1 Down
	webbutton2 Up
	webbutton3 Disable
	
	*or*
	
	backlog webbutton1 Down ; webbutton2 Up ; webbutton3 Disable
	
**Set Web Button Timer.  This will automatically turn off the motor after 0.x seconds.**  

*Note: Adjust as needed, based on the time it takes to raise the Solar Panels (as this generally will be longer than lowering).* 

	pulsetime1 160
	pulsetime2 160

	*or*

	backlog pulsetime1 160 ; pulsetime2 160


The above will setup the below Buttons

![](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Tasmota-WebUI-Main.png)
	
Setup Timers.  This is to automatically raise and lower the panels are certain times, days etc.  *Configure as required.*

**Up, or Raise.  This example will extend the linear motor(s), so raising the panels, daily at 1300**

	Timer1 {"Enable":1,"Mode" :0,"Time":"13:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":1,"Action":0}
	Timer2 {"Enable":1,"Mode" :0,"Time":"13:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":2,"Action":1}

	*or*
	
	backlog Timer1 {"Enable":1,"Mode" :0,"Time":"13:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":1,"Action":0} ; Timer2 {"Enable":1,"Mode" :0,"Time":"13:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":2,"Action":1}


**Down, or Lower.  This example will retract the linear motor(s), so lowering the panels, daily at 1800**

	Timer3 {"Enable":1,"Mode" :0,"Time":"18:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":1,"Action":1} 
	Timer4 {"Enable":1,"Mode" :0,"Time":"18:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":2,"Action":0} 
	
	*or*

	backlog Timer3 {"Enable":1,"Mode" :0,"Time":"18:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":1,"Action":1} ; Timer4 {"Enable":1,"Mode" :0,"Time":"18:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":2,"Action":0} 

	
**Nightly Reset.  This example will ensure Motor Outputs are Low (for Safety)  and Enable Controller.  Daily at 1900**

	Timer14 {"Enable":1,"Mode":0,"Time":"19:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":1,"Action":0}
	Timer15 {"Enable":1,"Mode":0,"Time":"19:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":2,"Action":0}
	Timer16 {"Enable":1,"Mode":0,"Time":"19:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":3,"Action":0}
	
	*or*
	
	backlog Timer14 {"Enable":1,"Mode":0,"Time":"19:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":1,"Action":0} ; Timer15 {"Enable":1,"Mode":0,"Time":"19:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":2,"Action":0} ; Timer16 {"Enable":1,"Mode":0,"Time":"19:00","Window":0,"Days":"SMTWTFS","Repeat":0,"Output":3,"Action":0}

*Note: The days shown above 'SMTWTFS' could equally be a 1, such as '1111111'.   Any day with a 0 or -, will be ignored.*

The above will setup the below Timers

![](https://ditronix.net/wp-content/uploads/2023/04/LMIC-Tasmota-WebUI-Timer-Parameters.png)

**Set Static IP, rather than DHCP.  This example will set static IP of 192.168.1.60, Gateway 192.168.1.1, DNS 192.168.1.1**

	backlog IPAddress1 192.168.1.60 ; IPAddress2 192.168.1.1  ; IPAddress3 255.255.255.0  ; IPAddress4 192.168.1.1  ; restart 1

*Note: All these configurations could be added in one go! However, the backlog command has a maximum 500 character limit.*

