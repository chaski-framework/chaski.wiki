# How to Programatically Deploy a Wi-Fi hotspot with Chaski

## Purpose

This app serves to use client related Chaski services. The App enables users to connect to a Beacon (a Wi-Fi network prefixed with the following sequence *#%) and to disconnect from a Beacon. Closing the app will turn off Wi-Fi. 

The code contains parts which use a hidden API in order to create programmatically a Wi-Fi network (in Infrastructure Mode). On some Android devices, such as HTC devices, we experienced that firmware? blocked the access.
 
## Implementation 
First of all, you need to add these three binaries to the existing libs folder of your Android project:    
chaskiapilib.jar
chaskimulticast.jar
chaskiwifiaplib.jar

### Manifest
In order to have access to the network states, wifi state and etc., you should add the following permissions to the manifest.xml of your project:
