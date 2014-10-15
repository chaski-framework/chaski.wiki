# Welcome to the Chaski wiki! 

_Chaski framework - a Lightweight Framework for Wi-Fi Tethering in Android_

Chaski is a framework for Android supporting the tethering between off-the-shelf Android devices. The main goal of developing such lightweight framework is to enable serendipitous communications between Android devices through common Wi-Fi. For this Wi-Fi networks in using the 802.11 in Infrastructure mode (1 Access Point and arbitrary number of clients) are created in ad-hoc manner. 

This framework originated from gaining promising experiences when exploring core features of two mobile ad-hoc systems [#add links]. The Chaski framework is meant to support any Android programmer to develop apps using the Wi-Fi tethering feature. 

The main features of this framework include: 
* Deploying a Wi-Fi access point
* Connecting to a Wi-Fi access point
* Querying the number of Wi-Fi clients

The code for deploying contains parts which use via [Java Reflection](http://docs.oracle.com/javase/tutorial/reflect/) a hidden API in order to create programmatically a Wi-Fi network. On some Android devices, such as HTC devices, tests revealed that the firmware blocked the access to the hidden methods of the [android.net.wifi.WifiManager](http://developer.android.com/reference/android/net/wifi/WifiManager.html) class.

This page documents the API (#add link). 

Though, the easiest way is to see how to use the Chaski framework is to follow the [getting started](https://github.com/chaski-framework/chaski/wiki/Getting-Started) section.