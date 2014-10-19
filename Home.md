# Welcome to the Chaski wiki! 

_Chaski framework - a Lightweight Framework for Wi-Fi Tethering in Android_

Chaski is a minimalistic, generic framework for Android supporting the tethering between off-the-shelf Android devices. 

For this Wi-Fi networks are created using common Wi-Fi technology, i.e. the 802.11 in Infrastructure mode (1 Access Point and arbitrary number of clients) as illustrated by the image below. 


![Common Wi-Fi network (802.11 Infrastructure Mode)](https://github.com/chaski-framework/chaski-framework.github.io/blob/master/images/wifi_infra_network.png) 


The main features of the Chaski framework include: 
* Deploying a Wi-Fi access point
* Connecting to a Wi-Fi access point
* Querying the number of Wi-Fi clients

In the frame of my PhD I developed inside the emergency response domain two mobile ad-hoc systems ([Help Beacons](http://dl.acm.org/citation.cfm?id=2557002) and [Local Cloud](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=5&cad=rja&uact=8&ved=0CEYQFjAE&url=http%3A%2F%2Fiscram2014.ist.psu.edu%2Fsites%2Fdefault%2Ffiles%2Fmisc%2Fproceedings%2Fp35.pdf&ei=cGlDVIn4Jaq_ygO0x4DQCA&usg=AFQjCNFYIU2X0kwRgO1Hk5DKwRF76PcWDA&sig2=6WY9eWQzv9KE_sP0yh39bQ&bvm=bv.77648437,d.ZWU)). Both systems enable  serendipitous communications between Android devices. Promising (and at the same time generalizable) core features of both systems were extracted into the Chaski framework with the goal to support any Android programmers to develop rapidly apps based on Wi-Fi infrastructure networks.

The code for deploying contains parts which use via [Java Reflection](http://docs.oracle.com/javase/tutorial/reflect/) a hidden API in order to create programmatically a Wi-Fi access point. 

On some Android devices, such as HTC devices, tests revealed that the firmware blocked the access to the hidden methods of the [android.net.wifi.WifiManager](http://developer.android.com/reference/android/net/wifi/WifiManager.html) class.

This page documents the API (#add link). 

Though, the easiest way is to see how to use the Chaski framework is to follow the [getting started](https://github.com/chaski-framework/chaski/wiki/Getting-Started) section.