# RaspAP

Executing the Quick Start installer from [RaspAP](https://raspap.com/) worked like a charm! I followed the default decisions, though probably most of the sub modules do not really make much sense for this application.

Of course I changed the default passwords and SSID... :-)

The module configures the "first" (?) WLAN adapter as AP/Hotspot as described on the web page. Just remember that the "default" WLAN adapter cannot be used for other network connections without deactivating the AP, so you'll have to use the ethernet adapter (or an additional USB WLAN adapter) to access the internet.

The module also implements DHCP and offers to configure the interesting DHCP settings, like DNS server address and static shares, on its configuration web page. By default this configuration page uses unencrypted HTTP on port 80, though the project page also claims to support certificates for HTTPS connections. 

# nginx

As many other people do it, I'll use nginx as a reverse proxy. nginx will do the TLS-communication with the client's browser, so there's only one place to manage keys and certificates.

Then nginx will forward the communication to the "real" target, for example the node process or the RaspAP configuration.

## Certificate

I created a CA and certificate as described on [StackExchange](https://stackoverflow.com/questions/59738140/why-is-firefox-not-trusting-my-self-signed-certificate#77009337), with the exception that I did not do step (adding the CA's root certificate to Firefox's storage). Instead I manually created the "security exception" by explicitly allowing the server's certificate.

It has the (quite subtle) difference that my browser won't automatically accept other certificates of my own CA, so noone can create fake certificates for me by stealing my CA's keys.

## Setup
