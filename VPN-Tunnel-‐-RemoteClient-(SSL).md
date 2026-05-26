# RemoteClient VPN

Plug in the computer which would be acting as the remote client to a non management port of the firewall’s switch 

![Remote1](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step1%20-%20Non%20management%20port.png?raw=true)

Configure the addressing of the port, we are using DHCP for ease of use here. 

![Remote2](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step2%20-%20Port%20Addressing.png?raw=true)

Go to User & Authentication > Add new user 

![Step3](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step3%20-%20Create%20New%20User.png?raw=true)

![step4](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step4%20-%20Local%20User.png?raw=true)

We will select “local user”

Give the user credentials 

![Step5](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step5%20-%20Remote%20User.png?raw=true)

In the user creation mode, we can add them to a new group, while creating a new group at the same time

![Step6](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step6%20-%20Add%20a%20Group.png?raw=true)

![Step7](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step7%20-%20User%202%20Group.png?raw=true)

![Step8](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step8%20-%20Add%20user%20to%20group.png?raw=true)

After configuring a user and group, we will now configure a SSL VPN Portal

![Step9](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step9%20-%20Create%20Portal.png?raw=true)

After configuring the portal settings, you may add bookmarks, but they are not necessary for the overall functionality of the ssl remote access vpn

Go to VPN > SSLVPN Settings, and make sure that SSL VPN is enabled
Additionally, Pick the interface that will take clients on 
Also list a port to listen on, making sure that this port is not being used by another service 

![Step10](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step10%20-%20Enable%20SSLVPN.png?raw=true)

You may use a new certificate if you for improving the user experience and overall security of the system, however, for this instance we are purely testing the functionality of a remote access vpn client 

![Step11](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step11%20-%20Specify%20Certificate.png?raw=true)

Ensure that “allow access from any host” is selected 
Automatically assign addresses to the range we picked from a rule earlier 

![Step12](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step12%20-%20Portal%20Mapping.png?raw=true)

![Step13](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step13%20-%20Group%20to%20Portal.png?raw=true)

![Step14](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step13%20-%20Group%20to%20Portal.png?raw=true)

Ensure that both fields are set to the new portal name we created, and that the new user group that we made was mapped to remoteportal from remoteusergroup 

After completing the SSL VPN initial config, we still need to put a policy in place to allow traffic to flow 

![Step15](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step15%20-%20Firewall%20Policy.png?raw=true)

After ensuring that the policy is enacted and correct, you should now access the client that you wish to use as a remote client, this would be connected to port 2 in our case.
After going to the fortinet website, we will download the remoteclient software so that we can login 

After installing FortiClient, enter the details of the VPN, including its port number and address 

![Step16](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step16%20-%20FortiClient.png?raw=true)

After configuring the VPN connection details, enter the credentials for your user account 

![Step17](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step17%20-%20Client%20Login.png?raw=true) 

After inputting the correct credentials, wait for the connection to be made

![Step18](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step18%20-%20Connect.png?raw=true)

Once connected test a ping from the client

![Step19](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step19%20-%20Ping.png?raw=true)

You're all set! This is what a successful connection looks like in the GUI of FortiClient for windows

![Step20](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/RemoteAccess/Step20%20-%20Confirm.png?raw=true)

