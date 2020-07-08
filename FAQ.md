
##### Q：When the software is running, the status bar shows the VPN icon, does the software provide VPN service?

A: No, this software uses a network extension API to capture traffic over a VPN and does not provide any VPN services



#### Q: Why do I need to install a root certificate?

A: To decrypt Https traffic, you need to use the root certificate to generate a self-signed certificate. Generated credentials can only be trusted



#### Q: Will my data be uploaded?

A: No, all data is stored locally.



#### Q: Why is my root certificate configured correctly and some of the Https site traffic is still not viewable?

A: Some websites use public key binding technology (HPKP) and trust only specified certificates, so they cannot decrypt traffic. Some websites are already ignored in the default configuration, and you can ignore other such websites by adding rules.



### Q: What does [default action] in the configuration mean?

A: The default action is the action to be performed when all the rule files don't match, and the default is to capture traffic



### Q: What do the [actions] in the rules mean, respectively?

A: There are the following three

1. denied: the connection is denied and is directly disconnected when a request is received
2. Recording: grabbing packets and recording request data
3. Ignore: direct connection, no request data recorded
