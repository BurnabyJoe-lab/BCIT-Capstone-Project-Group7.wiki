FortiGate Configuration

Ensure VPN tunnel is up, refer to VPN Tunnel section
Log & Report - Log Settings
Toggle on “Send log to syslog”, type in Splunk Server IP address. 

Make sure Log Settings have both Event Logging and Local Traffic Log “All” selected.
![Step1 - Log Settings ](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/fc23277a1288b0aea3c361b082d15a66a5f88984/screenshots/AttackSimulation/FortiGate/Step1%20-%20Log%20Settings.png)

Policy & Objects - Firewall Policy
Click on both vpn<>Internal network policies
Under Logging Options, select All Sessions as Log Allowed Traffic

![Firewall Policy](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/fc23277a1288b0aea3c361b082d15a66a5f88984/screenshots/AttackSimulation/FortiGate/Step2%20-%20Policy%20%26%20Objects.png)

![Log Allowed Traffic](https://github.com/BurnabyJoe-lab/BCIT-Capstone-Project-Group7/blob/main/screenshots/AttackSimulation/FortiGate/Step3%20-%20Firewall%20Policy.png?raw=true)

Open FortiGate CLI Console on the right hand corner
Set syslog port to the desired port number








To enable DOS filtering - System - Feature Visibility 
Toggle on DoS Policy






IPv4 DoS Policy will appear under Policy & Objects 
Give it a name
Change incoming interface to the interface to the Internal (The branch site LAN interface)
Determine destination address and service 


Now the nmap traffic from kali will be marked as anomaly and appear under Log & Report -Anomaly

For the brute force traffic form Kali, FortiGate will still receive under Forward Traffic.
