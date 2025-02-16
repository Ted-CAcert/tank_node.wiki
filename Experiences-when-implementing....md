# Goals

The goal was to implement a solution where the rasptank can be deployed like an RC car: power on the rasptank, use a browser on a smartphone or a (maybe customized) [Steam Deck](https://en.wikipedia.org/wiki/Steam_Deck) as your control device and get going.

The control device should be as generic as possible. A browser on a smartphone should be enough, but of course it should also be possible to use a game pad controller with a joystick.

There should be no requirements for other external infrastructure like a WLAN or mobile internet.

## Design Decisions

To keep requirements on the control device low, the WLAN hotspot will be implemented in the rasptank.

Since JavaScript will be needed for the browser frontend anyway, the backend will be implemented as a node.js service. OK, I also wanted to get some training with node.js since I need it in other projects. ;-)

# Modules

## RaspAP

Executing the Quick Start installer from [RaspAP](https://raspap.com/) worked like a charm! I followed the default decisions, though probably most of the sub modules do not really make much sense for this application.

Of course I changed the default passwords and SSID... :-)

The module configures the "first" (?) WLAN adapter as AP/Hotspot as described on the web page. Just remember that the "default" WLAN adapter cannot be used for other network connections without deactivating the AP, so you'll have to use the ethernet adapter (or an additional USB WLAN adapter) to access the internet.

The module also implements DHCP and offers to configure the interesting DHCP settings, like DNS server address and static shares, on its configuration web page. By default this configuration page uses unencrypted HTTP on port 80, though the project page also claims to support certificates for HTTPS connections. 

## nginx

As many other people do it, I'll use nginx as a reverse proxy. nginx will do the TLS-communication with the client's browser, so there's only one place to manage keys and certificates.

Then nginx will forward the communication to the "real" target, for example the node process or the RaspAP configuration.

### Certificate

I created a CA and certificate as described on [StackExchange](https://stackoverflow.com/questions/59738140/why-is-firefox-not-trusting-my-self-signed-certificate#77009337), with the exception that I did not do step (adding the CA's root certificate to Firefox's storage). Instead I manually created the "security exception" by explicitly allowing the server's certificate.

It has the (quite subtle) difference that my browser won't automatically accept other certificates of my own CA, so noone can create fake certificates for me by stealing my CA's keys.

The name lookup can be achieved using the [.local internet domain](https://en.wikipedia.org/wiki/.local), so in my case rasptank01.local resolves to its (IPv4) IP address on my laptop when the laptop is connected to the RaspAP hotspot. Therefor this name should be included in the certificate as one of the Subject Alt Names.  

### Setup

Using the nginx default site as basis.

 * Changing the http port to 8080, to avoid collision with the lighttp-server of RaspAP. _Probably the Non-secure server is not needed at all, but let's have it there for the moment..._
 * Uncomment the listen lines for SSL
 * Adding the ssl_certificate and ssl_certificate_key entries, pointing to the server certificate's files created above
 * Adding forward for the tank node server: `location /rasptank/control { proxy_pass http://localhost:3000; }`
 * Maybe adding forward for RaspAP: `location /raspap { proxy_pass http://localhost:80; }`. _This is a bit more complicated because RaspAP seems to use host relative paths..._
 * For serving files directly a directory structure is created below nginx's root directory (/var/www/html in my case):
   * rasptank to put all of it into one directory
   * rasptank/data as the directory where the node process writes data files for downloads. _Since my node process runs as root for esier access to hardware functions, ownership and access rights should not be relevant._
   * rasptank/ui as a softlink to the frontend directory of the repository. In my case this is created by `sudo ln -s /home/pi/Development/tank_node/frontend/ ui`

## Gamepads

I'm using two gamepads, one "0e6f-02a7-PDP Xbox One Controller" and a cheap "0079-0006-Microntek              USB Joystick          ".

The big advantage of the Xbox controller is that its left and right button are analog axis with are at -1 when not pressed, so allowing the full range of the button to carefully set the speed. The Microntec only has joystick axis, starting at 0 when unused.

