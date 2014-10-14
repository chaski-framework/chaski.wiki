# Welcome to the Chaski wiki! 

_Chaski framework - a Lightweight Framework for Wi-Fi Tethering in Android_

Chaski is a framework for Android supporting the tethering between off-the-shelf Android devices. The main goal of developing such lightweight framework is to enable serendipitous communications between Android devices through common Wi-Fi. For this Wi-Fi networks in using the 802.11 in Infrastructure mode (1 Access Point and arbitrary number of clients) are created in ad-hoc manner. 

This framework from gaining promising experiences when exploring core features of the Help Beacons system [#add link] and the Local Cloud [#add link] system. It is meant to support any Android developer to develop apps using the Wi-Fi tethering feature. 

The main features of this framework include: 
* Deploying a Wi-Fi access point
* Connecting to a Wi-Fi access points
* Querying the number of clients

The code for deploying contains parts which use a hidden API in order to create programmatically a Wi-Fi network. On some Android devices, such as HTC devices, tests revealed that the firmware blocked the access to the hidden methods of the [android.net.wifi.WifiManager](http://developer.android.com/reference/android/net/wifi/WifiManager.html) class.

This page documents the API (#add link). Further, two tutorials (#add link) demonstrate how to use the framework.