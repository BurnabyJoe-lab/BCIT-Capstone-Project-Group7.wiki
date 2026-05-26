**_This guide is adapted directly from our friends at fortigate!_**
[Fortigate Guide](https://docs.fortinet.com/document/fortigate/5.4.0/cookbook/361386/protecting-a-web-server-with-dmz)

A DMZ, or DeMilitarized Zone - is an isolated secure network. In the case of fortigate firewalls is a separate network that allows access when specifically allowed. The general principle of a DMZ is to allow, yet isolate. We will allow outside accessa to our DMZ, so that external users may use our server, however, this server is installed on the DMZ, providing a layer of network isolation in the case of an attack or breach. 

Go to Network > Interfaces 

Hover over the ports of your firewall, you should have a dedicated DMZ port, which would make organization much easier. DMZ port will be used for this guide.
Click on “DMZ” interface to enter the “edit interface” menu

Select an Addressing scheme that fits with your project’s vision. In our instance we are focused on the number 7. So our network will be 10.77.77.1/24 . This is a private address.

For an increased level of security, you may go ahead and uncheck all of the administrative access ipv4 settings

Since our firewall has the “device detection” feature, we will go ahead and enable it. 

This feature will allow us to do some MAC address filtering, which is important for running a server in 2026. Our server IP address will be a private address, but in a different network than the DMZ address. 172.17.77.77/24 is the server in this example.
 Create a Virtual IP (VIP) - Policy & Objects > Virtual IPs 

We are using the WAN link that is port 7, which is set up as an external WAN port which is DHCP. 
We note the 172.17.77.77 address (address of the server) and its translation to 10.77.77.7 (server’s address on the dmz network)
We also map port 80 to port 80

We will also forward port 443 as well, so that we can use HTTPS

Next, we will need to create a firewall policy, go to Policy & Objects > Firewall Policy > Add new 

These are the settings that we will be using, our incoming interface is WAN1 (internet) and it will be coming out through the DMZ network. 

ENSURE NAT IS DISABLED 

We now need to make an internal to DMZ policy, to allow internal devices to access the DMZ. Once Again, Ensure that nat is disabled. 


We need to create a HTTP apache server  + SSH server to get it running and test the actual access to this network, and then document it here. So long as the server is 172.17.77.77/24, and serves a webpage via HTTP or HTTPS via the DMZ, or the Internal Network
