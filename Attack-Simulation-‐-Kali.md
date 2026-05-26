Overview

This simulation demonstrates an internal threat scenario in which a compromised host within the branch office network performs reconnaissance and brute-force attacks against systems in the HQ network through a trusted site-to-site IPsec VPN connection.

Traffic generated during the attacks was inspected and logged by the FortiGate firewalls, then forwarded to the Splunk server for centralized monitoring, analysis, and attack detection.

**Kali Network Setting**
1. Bridge the Kali Attack machine to the branch subnet, we will be using this kali to attack the management pc in the branch site (192.168.1.0/24), in this case we are using 192.168.2.0/24. 
- Kali receives a DHCP address from the server: 192.168.2.111

<img width="624" height="344" alt="Step1 - IP Address" src="https://github.com/user-attachments/assets/070f3615-8fd0-44a1-a224-947e58fd7e1c" />

2. Check connectivity between Kali and the target

<img width="624" height="167" alt="Step2 - Connectivity" src="https://github.com/user-attachments/assets/7c72da65-1e16-46d0-9493-a8e932c7d081" />


**Port scan target with nmap**

<img width="624" height="356" alt="Step3 - NMAP" src="https://github.com/user-attachments/assets/360a276e-2e55-4c70-b256-c696f3117fdc" />


**Brute force with Hydra**
1. Create a password list 
<img width="624" height="268" alt="Step4 - Passlist" src="https://github.com/user-attachments/assets/27785476-9b4c-4a73-af51-21e9b863c021" />

2. Run Hydra
<img width="624" height="235" alt="Step5 - Hydra" src="https://github.com/user-attachments/assets/22fa4e9d-c13e-4bc7-ad0e-86dc671950e8" />



