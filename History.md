# Name

"The Chasquis (also Chaskis) were agile and highly trained runners that delivered messages,[1] royal delicacies such as fish[2] and other objects throughout the Inca Empire, principally in the service of the Sapa Inca." (see [Wikipedia](http://en.wikipedia.org/wiki/Chaski)) 

Inspired by this the Chaski framework was developed to allow for straightforward networking of neighboring smartphones.

# Evolution of the framework

In the frame of my PhD I developed inside the emergency response domain two mobile ad-hoc systems ([Help Beacons](http://dl.acm.org/citation.cfm?id=2557002) and [Local Cloud](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=5&cad=rja&uact=8&ved=0CEYQFjAE&url=http%3A%2F%2Fiscram2014.ist.psu.edu%2Fsites%2Fdefault%2Ffiles%2Fmisc%2Fproceedings%2Fp35.pdf&ei=cGlDVIn4Jaq_ygO0x4DQCA&usg=AFQjCNFYIU2X0kwRgO1Hk5DKwRF76PcWDA&sig2=6WY9eWQzv9KE_sP0yh39bQ&bvm=bv.77648437,d.ZWU)). 

Both systems enable  serendipitous communications between Android devices. 

Promising (and at the same time generalizable) core features of both systems, such as enabling a Wi-Fi access point,  were extracted into the Chaski framework. By this any Android developer can rapidly build apps based on Wi-Fi infrastructure networks. 

Both apps also leverage TCP/IP and UDP sockets on top of 802.11 Infrastructure mode networks. But, as the programming of sockets is highly application specific such constructs were not extracted into the generic Chaski framework. 