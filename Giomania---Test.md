# Contents

[Introduction [2](#introduction)](#introduction)

[Project Overview [2](#project-overview)](#project-overview)

[Dirac Live® Bass Control Information [3](#_Toc88287421)](#_Toc88287421)

[Overview [3](#overview-1)](#overview-1)

#  

# Introduction

AVS Forum members SOWK and SirMaster have created an incredible, immersive aspect to the home theater experience by adding wind with fans. I have experienced this first-hand at SOWK's theater, and it is incredible, immersive, and unique.

The wind effects are currently created by a few wind artists (SOWK, ???, ???), but may be created by the end users as well. The effects are tailored to a specific title, frame by frame; the D-Box motion actuator system works the same way, as titles are individually coded. The goal is for the effect to be subtle, immersing you further into the film experience, and not taking you out of said experience.

A little explanation about the name is warranted. Most theaters have 2D (sight and sound), and adding wind would be third D. SOWKs theater features D-Box chairs, so since he already had the third D, adding the wind was his fourth D, hence the name of the project. They have created a thread on AVS Forum titled [4D Theater Wind Effect - DIY Home Theater Project](https://www.avsforum.com/threads/4d-theater-wind-effect-diy-home-theater-project.3152346/), with a lot of information at the beginning of the thread.

# Project Overview

One of the bigger challenges obtaining the Bill of Materials (BOM) for the project has been sourcing the proper fans. The project initially started with fans controlled via IR, and that required fans with discrete IR speed controls, not the typical IR controls that cycled through the various speeds. IR controlled fans with this specific IR control were rare, so the project is moving on to using fans with manual individual speed controls that can be controlled via a network-enabled relay.

While all this information is covered in the AVS forum thread above, here are the items required.

-   A source device running MPC-BE / MPC-HC / Kodi / Plex

    -   An HTPC is required for MPC-BE / MPC-HC

    -   Kodi is the next best option, as it can be used on many android streaming devices. It works well with the Nvidia Shield.

    -   While Plex works, it reports playback position in seconds, not milliseconds, so accuracy is reduced, and therefore, Plex is not preferred.

-   A computer with Microsoft Windows OS to host the [HTFanControl](https://github.com/nicko88/HTFanControl/releases/latest) software.

    -   Raspberry Pi support coming soon.

-   4-channel AC relay for controlling manual three or four-speed fans.

-   Manual three or four-speed fan.

    -   Four-speed fans are difficult to find.

-   Smart plugs to individually control power to multiple relays.

    -   The fans add noise to the room, and increase \~3 dB with each additional fan. The intent with this additional hardware is to only use the fans for the seats that are occupied, and therefore minimize the additional noise. This will help to maintain immersion if wind is coded during quiet passages, by minimizing the noise level.

    -   In a system with three fans for three front seats, really only two smart plugs would be required, as one fan would always be in use.

# 4-channel AC Relay Setup

The 4-channel AC relay is used for controlling manual three or four-speed fans. The below instructions are courtesy of AVS Forum member AndreNewman.

## Overview

The relay dimensions (L x W x D) are: 4.5" x 3.5" x 1.5". The connections are made via dry contact terminals. The LEDs next to the power connections are bright, so I used a Light Dim adhesive shade to reduce the brightness. <https://lightdims.com/index.php>

![](media/image1.png){width="2.31200021872266in" height="2.1373654855643043in"} ![](media/image2.png){width="2.44in" height="2.16758530183727in"}

## Initial Setup

Initial setup is similar to many Wi-Fi only IoT devices.

1.  Connect power to the relay and select the device Wi-Fi.

2.  The below Wi-Fi configuration page will open automatically after 1-2 minutes.

    1.  Enter your Wi-Fi credentials.

> ![](media/image3.png){width="1.9855708661417324in" height="4.29599956255468in"}

3.  The device will connect to your Wi-Fi.

4.  Log into your router to determine the IP address obtained via DHCP.

5.  Use the IP address to log into the Tasmota interface.

    1.  Google Chrome desktop version 96.0 did not allow me to access the device until I upgraded the firmware, so I used the Chrome browser on a mobile device.

6.  Upgrade the device firmware.

    1.  From the Main Menu below, select "Firmware Upgrade".

    2.  Select "Start upgrade" in the top section, "Upgrade by web server".

> ![](media/image4.png){width="2.0in" height="2.714666447944007in"}

7.  Configure MQTT.

    1.  From the main menu, select "Configuration".

    2.  From the configuration page below, select "Configure MQTT".

> ![](media/image5.png){width="2.0in" height="4.198346456692914in"}

3.  Enter the following parameters:

    1.  Host: Enter the IP address of the device hosting the HTFanControl software.

    2.  User: HTFan

    3.  Topic: HTFan

        1.  HTFan is short but descriptive; the longer the Topic, the more traffic sent by MQTT.

4.  Select "Save" to save the configuration.

    1.  The relay will click and restart.

> ![](media/image6.png){width="1.9883070866141732in" height="3.96in"}

8.  Configure the Console.

    1.  From the main menu, select "Console".

> ![](media/image4.png){width="2.0in" height="2.714666447944007in"}

2.  The Console menu has a command line and a log of events.

    1.  There will be "Connection failed" messages if the HTFanControl software has not yet been configured.

> ![](media/image7.png){width="2.935999562554681in" height="2.694783464566929in"}

3.  The commands entered below instruct the controller to do the following:

    1.  Interlock, so only one relay is ever on at once.

    2.  Reset relays on power cycle or reset so it does not retain the status.

    3.  Switch the relays via commands sent by MQTT.

4.  Enter each command string below, and then press "Enter" after each line.

    1.  Interlock 1,2,3,4

    2.  Interlock on

    3.  PowerOnState off

    4.  SetOption63 1

    5.  SetOption 0

    6.  Rule1 on event#s1 do power1 1 endon on event#s2 do power2 1 endon on event#s3 do power3 1 endon on event#s4 do power4 1 endon on event#s0 do power0 0 endon

    7.  Rule1 on

    8.  Restart 1

5.  The device will click and reboot; it takes about 30 seconds.

&nbsp;

9.  After the device reboots, the various relay buttons (Toggle 1-4) can be tested.

    1.  If the interlock configuration is working, when the toggle buttons for each relay are clicked, it turns the other relays off, so only one is on at a time.

    2.  There is a quick, but audible double click if one relay is on and another is switched on.

    3.  To turn them all off, click the one that is currently on.

10. Wire the fan to the relay.

## Troubleshooting

1.  Here is a closeup of the LED array. If you are experiencing issues with the relay, this may help identify a blinking LED to assist with searching for assistance.

![](media/image8.png){width="3.137952755905512in" height="2.1120833333333335in"} ![](media/image9.png){width="3.138753280839895in" height="2.103999343832021in"}

# Fan Wiring

## Overview

Mains power need to be connected to L&N on the bottom side.

of the relay

the middle pin is what\'s called common (COM)

and that is where he has the neutral wire connected

the black from the fan into the first relay. 

then he just bridges COM into each relay

the bottom pin is NO

normally open

meaning its not connected when the relay is unpowered

and is closed when the relay is energized

hes not using the top pin which is the opposite (NC)

normally closed

in his pic he only has 2 wires coming from the switches

the speeds are Grey (low), Orange (Medium), Red (High)

he has the red connected to the switch still so that he can turn the relay unit on and off with the switch probably

![Image](media/image10.png){width="2.83200021872266in" height="3.773882327209099in"} ![](media/image11.png){width="3.2665288713910763in" height="3.7675284339457566in"}

## Honeywell HT-900 Fan

The Honeywell HT-900 is an 11" round, manual three-speed fan; it is available for \$15.99 (11/2021) at [Amazon](https://www.amazon.com/Honeywell-HT-900-TurboForce-Circulator-Black/dp/B001R1RXUG?th=1). It can be placed on the floor in front of the screen wall and directed at the seating area with relative ease.

![](media/image12.png){width="0.7155161854768154in" height="0.7120002187226596in"}

I measured the decibel levels of one fan from the MLP (about 11\' from the fan) using the NIOSH app on my iPhone:\
\
Room noise floor, without projector running: 28.2 dB\
High speed 40.9 dB\
Medium speed 37.1 dB\
Low speed 33.5 dB\
\
For air movement, they seem like a sufficient amount of air on all speeds at my seated listening position, based upon my memory from visiting the SOWK theater. 

The fan teardown was easy; all screws are removable with a standard #2 Phillips head screwdriver. There are six screws holding on the front half of the outer cover, 2 screws for the fan blade / armature assembly, 4 screws for the motor, 1 screw for the switch bracket / cover, and 1 screw for the capacitor bracket / cover. Below are photos of the disassembled unit.

Switch still inside the slot Switch outside of the slot

![](media/image13.jpeg){width="3.499896106736658in" height="2.6251093613298337in"} ![Image](media/image14.jpeg){width="2.6480008748906387in" height="3.528688757655293in"}

To prepare for wiring to the relay, remove the wires from the switch. They are held captive by the spring force of the metal contact, so insert a small screwdriver, push back the metal clip, and the wire can be pulled out. See photos below for details.

![](media/image15.png){width="1.9869258530183727in" height="2.376000656167979in"} ![](media/image16.jpeg){width="2.373455818022747in" height="1.780851924759405in"}

For the wiring, the switch is wired as follows:

Switch terminal L is power (Neutral); black wire. The Hot wire for power goes to the motor.

Switch terminal 1 is high speed; red wire.

Switch terminal 2 is medium speed; yellow wire.

Switch terminal 3 is low speed; grey wire.

Top of switch with knob removed Bottom of switch showing terminal labels

![](media/image17.png){width="3.038938101487314in" height="2.4233333333333333in"} ![](media/image18.jpeg){width="2.405324803149606in" height="3.1194149168853893in"}

I took apart the switch to see how the contacts are made for the various speeds, and confirming the correct wires for the various speeds. The switch terminal numbers are marked for the switch position, not the fan speeds, as the switch goes Off, High, Medium, Low.

![](media/image19.jpeg){width="1.7597222222222222in" height="2.024349300087489in"} ![](media/image20.jpeg){width="1.519537401574803in" height="1.8582425634295714in"} ![](media/image21.jpeg){width="1.5194444444444444in" height="1.770246062992126in"} ![](media/image22.jpeg){width="1.4555555555555555in" height="1.685191382327209in"} ![](media/image23.jpeg){width="1.76in" height="2.723533464566929in"} ![](media/image24.jpeg){width="1.5119991251093614in" height="2.723619860017498in"} ![](media/image25.jpeg){width="1.52in" height="2.7311450131233594in"} ![](media/image26.jpeg){width="1.456000656167979in" height="2.7413549868766403in"}

# MQTT Broker Program Installation & Setup

## Overview

The Tasmota relay is controlled using a protocol called MQTT, a mature real-time control protocol that is commonly used by some of the better IoT devices.

## Mosquitto Program Setup

1.  [Eclipse Mosquitto](https://mosquitto.org/) is an open source (EPL/EDL licensed) message broker that implements the MQTT protocol versions 5.0, 3.1.1 and 3.1. It is available for all operation systems; [download it here](https://mosquitto.org/download).

2.  Click on the installation file and install it.

3.  Navigate to the folder where the program was installed.

4.  Locate and open the "mosquito.conf" file in Notepad.

5.  As of mosquitto 2.0, to listen on addresses other than localhost, you need to have a config file with a \"listener\" line plus some authentication option. At its most wide-open, you could have a simple config file with only two lines:

> listener 1883
>
> allow_anonymous true

It is, of course, better to restrict the listener to IP addresses and it\'s often better to use some kind of authentication mechanism rather than leaving your server wide open. Alternatively, the existing config file can be modified as indicated below.

6.  In the beginning of the file, change the line "#allow_anonymous" to "allow_anonymous true".

7.  In the file, find the "Listeners" section.

    1.  It is about 1/10 of the way down, or you can use the find function to search for "#listener".

8.  Change "#listener" to "listener 1883"

    1.  This ensures that Mosquitto is listening on port 1883.

9.  Save the modified "mosquito.conf" file.

    1.  If there is a permission error when attempting to save the file, save it to your documents folder, then copy the file over to the folder where the program was installed.

10. Restart the computer for the changes to take effect.

## MQTT Explorer Program

[MQTT Explorer](http://mqtt-explorer.com/) is another alternative program mentioned by \@SirMaster. This program was not used in the authors system, so there are no further details.

# HT Fan Control Program Installation & Setup

## Overview

HTFanControl is hosted on Github at [this link](https://github.com/nicko88/HTFanControl/releases/latest). Download the program, unzip it, and move it to a folder of your choice on the computer.

## Program Setup

1.  Launch the program for the first time, and it will create several folders and a .JSON file in the location where you decided to place the program.

2.  Find the program icon ![](media/image27.png){width="0.16in" height="0.16in"} in the task bar, right click on it, and select:

    1.  "Start HTFanControl Automatically".

    2.  "Open Web UI".

3.  Select the "Settings" tab in the program Web UI.

![](media/image28.png){width="5.951999125109361in" height="1.644430227471566in"}

![](media/image29.png){width="4.48799978127734in" height="5.306961942257218in"}

4.  Change the "Fan Control Type" to MQTT.

    1.  This is the communication protocol used with the Tasmota relays.

5.  Enter the following MQTT settings:

    -   MQTT IP: 127.0.0.1 if the MQTT Broker is on the same computer.

    -   Port (optional): Leave blank.

    -   OFF Topic: cmnd/HTFan/EVENT OFF Payload: s0

    -   ECO Topic: cmnd/HTFan/EVENT ECO Payload: s1

    -   LOW Topic: cmnd/HTFan/EVENT LOW Payload: s2

    -   MED Topic: cmnd/HTFan/EVENT MED Payload: s3

    -   HIGH Topic: cmnd/HTFan/EVENT HIGH Payload: s4

6.  Set up the Media Player Type according the particular use case scenario.

7.  Select "Save Settings", then confirm in the dialog pop-up by selecting "OK".

8.  Select the "Settings" tab in the program Web UI.

9.  Select the "Fan Tester" tab in the program Web UI.

10. Test the various fan speeds.
