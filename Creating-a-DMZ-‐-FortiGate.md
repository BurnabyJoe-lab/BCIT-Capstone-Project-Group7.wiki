**_This guide is adapted directly from our friends at fortigate! © 2026 [Fortinet, Inc.](https://fortinet.com/)_**
[Fortigate Guide](https://docs.fortinet.com/document/fortigate/5.4.0/cookbook/361386/protecting-a-web-server-with-dmz)

A DMZ, or DeMilitarized Zone - is an isolated secure network. In the case of fortigate firewalls is a separate network that allows access when specifically allowed. The general principle of a DMZ is to allow, yet isolate. We will allow outside access to our DMZ, so that external users may use our server, however, this server is installed on the DMZ, providing a layer of network isolation in the case of an attack or breach. 

Go to Network > Interfaces 

![Step1](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step1%20-%20NetworkInterfaces.png?raw=true)

Hover over the ports of your firewall, you should have a dedicated DMZ port, which would make organization much easier. DMZ port will be used for this guide.
Click on “DMZ” interface to enter the “edit interface” menu

![Step2](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step2%20-%20Ethernet%20Interface.png?raw=true)

Select an Addressing scheme that fits with your project’s vision. In our instance we are focused on the number 7. So our network will be 10.77.77.1/24 . This is a private address.

![Step3](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step3%20-%20Dmz%20Topo.png?raw=true)

For an increased level of security, you may go ahead and uncheck all of the administrative access ipv4 settings

![Step4](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step4%20-%20Admin%20Access.png?raw=true)

Since our firewall has the “device detection” feature, we will go ahead and enable it. 

![Step5](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step5%20-%20Device%20Detection.png?raw=true)

This feature will allow us to do some MAC address filtering, which is important for running a server in 2026. 

Our server IP address will be a private address, but in a different network than the DMZ address. 172.17.77.77/24 is the server in this example.

Create a Virtual IP (VIP) - Policy & Objects > Virtual IPs 

![Step6](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step6%20-%20VirtualIP.png?raw=true)

![Step7](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step7%20-%20Port%20Map.png?raw=true)

We are using the WAN link that is port 7, which is set up as an external WAN port which is DHCP. 
We note the 172.17.77.77 address (address of the server) and its translation to 10.77.77.7 (server’s address on the dmz network)
We also map port 80 to port 80

We will also forward port 443 as well, so that we can use HTTPS

![Step8](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step8%20-%20Map2.png?raw=true)

Next, we will need to create a firewall policy, go to Policy & Objects > Firewall Policy > Add new 

![Step9](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step9%20-%20Policy.png?raw=true)

These are the settings that we will be using, our incoming interface is WAN1 (internet) and it will be coming out through the DMZ network. 

ENSURE NAT IS DISABLED 

![Step10](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step10%20-%20FirewallObjects.png?raw=true)

We now need to make an internal to DMZ policy, to allow internal devices to access the DMZ. Once Again, Ensure that nat is disabled. 

![Step11](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Step11%20-%20Policy2.png?raw=true)

After this, we have a DMZ set up for our Apache server. Running both HTTP and HTTPS 

For a more detailed Step by Step installation - You may follow this guide from the devs over at Ubuntu 

[Installing Apache - Aden Padilla - Ubuntu Tutorials ](https://ubuntu.com/tutorials/install-and-configure-apache#1-overview)

If you're having issues with Apache, ensure that the correct static IP is set on the server's interface(s). 
Additionally, you will need to ensure that Apache is indeed listening on ports 80 and 443. 
If you're continuing to have issues, you may need to ensure that firewall rules are not blocking inbound traffic. 

Since we are doing this just for testing purposes, we don't need to go too crazy with the cusomization, as the default Apache splash page is enough for our testing purposes. 

![Test1](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Apache%20HTTP.png?raw=true)

HTTP

![Test2](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/Apache%20HTTPS.png?raw=true)

HTTPS 

Accessing this from our PC on the 192.168.1.x network shows that an internal user may access the DMZ as intended. 

To Install a SSH server it would be incredibly easy, We can simply install it on the same system that is running Apache. 

[SSH Server Install Guide - Syed Asif for Medium.com](https://medium.com/@sydasif78/getting-started-with-openssh-a-guide-for-network-engineers-1ed524080529)


Installing SSH server 

Here we are ensuring that the ssh client is installed, and this output confirms that it’s running for us 

![Step2](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/SSHApache/Step2%20-%20SSHCLIENT.png?raw=true)

After this, we can install the openssh server package 

![Step3](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/SSHApache/Step3%20-%20SSHSERVER.png?raw=true)

The SSH service wasn’t running, it is critical that we get it going with the “systemctl enable –now” command 

![Step4](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/SSHApache/Step4%20-%20SSHEnable.png?raw=true)

Here we are ensuring that SSH is listening on port 22 

![Step5](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/DMZ/SSHApache/Step5%20-%20SSH%20Listen.png?raw=true)


To confirm connection to our ssh server, which we installed on our Apache server we would use the SAME address

From our pc 

``ssh johnpork@10.77.77.7 ``


