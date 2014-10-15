# How to Programatically Deploy a Wi-Fi hotspot with Chaski

## Purpose

This app serves to use client related Chaski services. The App enables users to connect to a Beacon (a Wi-Fi network prefixed with the following sequence *#%) and to disconnect from a Beacon. Closing the app will turn off Wi-Fi. 

The code contains parts which use a hidden API in order to create programmatically a Wi-Fi network (in Infrastructure Mode). On some Android devices, such as HTC devices, we experienced that firmware? blocked the access.
 
## Implementation 
First of all, you need to bind your project to the Chaski framework. This can be accomplished in two ways, either you copy the binaries from the project or you set the Android properties of your project to link to the Chaski API. Both approaches will be explained in the following. 

### Add Binaries

add these three binaries to the existing libs folder of your Android project:    
TBD
chaskiapilib.jar
chaskiwifiaplib.jar

###Add Chaksi project in settings

### Manifest
In order to have access to the network states, wifi state and etc., you should add the following permissions to the manifest.xml of your project:

 <uses-sdk
        android:minSdkVersion="8"
        android:targetSdkVersion="19" />
    
    <uses-feature android:name="android.hardware.wifi" />
    
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>
    <uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE" />
    <uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CHANGE_CONFIGURATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.WRITE_SETTINGS" /> 