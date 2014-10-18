# Welcome to the Chaski wiki! 

_Chaski framework - a Lightweight Framework for Wi-Fi Tethering in Android_

Chaski is a minimalistic, generic framework for Android supporting the tethering between off-the-shelf Android devices. 

For this Wi-Fi networks are created using common Wi-Fi technology, i.e. the 802.11 in Infrastructure mode (1 Access Point and arbitrary number of clients) as illustrated by the image below. 


![Common Wi-Fi network (802.11 Infrastructure Mode)](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/images/wifi_infra_network.png) 


The main features of the Chaski framework include: 
* Deploying a Wi-Fi access point
* Connecting to a Wi-Fi access point
* Querying the number of Wi-Fi clients

Chaski originated from gaining promising experiences when exploring two mobile ad-hoc systems [#add links] for the emergency response domain. Both systems enable the ad-hoc construction of Wi-Fi infrastructure networks to enable  serendipitous communications between Android devices. Promising core features were extracted into the generic Chaski framework to support any Android programmers to develop rapidly apps using the Wi-Fi tethering feature.

The code for deploying contains parts which use via [Java Reflection](http://docs.oracle.com/javase/tutorial/reflect/) a hidden API in order to create programmatically a Wi-Fi access point. 

On some Android devices, such as HTC devices, tests revealed that the firmware blocked the access to the hidden methods of the [android.net.wifi.WifiManager](http://developer.android.com/reference/android/net/wifi/WifiManager.html) class.

This page documents the API (#add link). 

Though, the easiest way is to see how to use the Chaski framework is to follow the [getting started](https://github.com/chaski-framework/chaski/wiki/Getting-Started) section.