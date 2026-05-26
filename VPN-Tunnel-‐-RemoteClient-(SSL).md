# RemoteClient VPN

Plug in the computer which would be acting as the remote client to a non management port of the firewall’s switch 

https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step1%20-%20Non%20management%20port.png?raw=true

Configure the addressing of the port, we are using DHCP for ease of use here. 

Go to User & Authentication > Add new user 

We will select “local user”

Give the user credentials 

In the user creation mode, we can add them to a new group, while creating a new group at the same time


After configuring a user and group, we will now configure a SSL VPN Portal

After configuring the portal settings, you may add bookmarks, but they are not necessary for the overall functionality of the ssl remote access vpn

Go to VPN > SSLVPN Settings, and make sure that SSL VPN is enabled
Additionally, Pick the interface that will take clients on 
Also list a port to listen on, making sure that this port is not being used by another service 

You may use a new certificate if you for improving the user experience and overall security of the system, however, for this instance we are purely testing the functionality of a remote access vpn client 
Ensure that “allow access from any host” is selected 
Automatically assign addresses to the range we picked from a rule earlier 



Ensure that both fields are set to the new portal name we created, and that the new user group that we made was mapped to remoteportal from remoteusergroup 
After completing the SSL VPN initial config, we still need to put a policy in place to allow traffic to flow 


After ensuring that the policy is enacted and correct, you should now access the client that you wish to use as a remote client, this would be connected to port 2 in our case.
After going to the fortinet website, we will download the remoteclient software so that we can login 








