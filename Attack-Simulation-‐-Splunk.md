1. Upload or install FortiNet App and its add-on for Splunk

<img width="624" height="336" alt="Step1 - Upload App" src="https://github.com/user-attachments/assets/308fc88e-7ccd-44d0-a891-419ad47554d3" />

<img width="624" height="256" alt="Step2 - Add Data" src="https://github.com/user-attachments/assets/4f4521c1-96ec-4c54-a33c-399d05f6b5a0" />

2. Settings - DATA - Data inputs, find UDP
<img width="625" height="379" alt="Step3 - Add Data" src="https://github.com/user-attachments/assets/796a8154-1640-4b82-9c16-e28c5024c6d1" />

<img width="624" height="411" alt="Step3 - Data Input" src="https://github.com/user-attachments/assets/81996111-f023-42c0-b141-af3588ec1eb0" />

<img width="625" height="379" alt="Step4 - UDP" src="https://github.com/user-attachments/assets/404111ef-acbf-4c9b-9af5-b19a91358140" />

3. Type in the port number where you want to receive the logs from , then hit next
<img width="624" height="412" alt="Step5 - Add Port" src="https://github.com/user-attachments/assets/91e8b52b-ed1a-4133-aa78-26713f732ece" />

4. Select fgt_log as source type, Fortinet FortiGate App for Splunk for App context, leave index as default, then hit Review and Submit.
<img width="624" height="392" alt="Step6 - Input Settings" src="https://github.com/user-attachments/assets/2954b7b5-9e8a-417e-9686-715a38da9b8e" />

5. Start searching by: Source=”udp:7070” (displays all logs through udp port 7070 over the selected time period)

<img width="624" height="357" alt="Step7 - Query" src="https://github.com/user-attachments/assets/55c8a85e-e0b1-4273-b087-98a0d8462c01" />

6. Count by source ip 
<img width="624" height="317" alt="Step8 - Count By Source IP" src="https://github.com/user-attachments/assets/38bc97d2-61f8-47d7-b261-e018e2bb8624" />

<img width="624" height="280" alt="Step8 5 - Bar Chart" src="https://github.com/user-attachments/assets/ac0b5476-b59e-4229-ae4d-2af7f8c82701" />

7. Below shows the total anomaly incidents captured by Fortigate by the name “ip_src_session”
<img width="624" height="276" alt="Step9 - Search by Port" src="https://github.com/user-attachments/assets/e6674e1d-0f15-4c2d-9a83-d3b90e600ee2" />

8. Below shows the total traffic count to HQ management pc at 192.168.1.113 by the source ip. 
From the chart we can tell there are mainly two src ip addresses, 192.168.2.110 (The branch management pc) and 192.168.2.111 (our kali machine)

<img width="624" height="252" alt="Step9 5 - Pie Chart" src="https://github.com/user-attachments/assets/cdda4fc6-ba67-4285-acf0-2be85d607ad6" />

9. BruteForce Attack Traffic

Below search lists the top 5 most used destination ports from source ip 192.168.2.111.
Port 3389 and port 135 get the most traffic and we can detect there might be a brute force targeting at the Windows Host through RDP

<img width="624" height="268" alt="step10 - Source UDP 7070" src="https://github.com/user-attachments/assets/b139ee22-6567-4055-b840-7a7f8ed0fa45" />




