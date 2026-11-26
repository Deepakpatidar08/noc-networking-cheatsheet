🌐 NOC Engineer Networking Cheat Sheet

<p align="center">
<img src="https://img.shields.io/badge/Networking-Professional-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/NOC-Operations-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/VoIP-SIP-orange?style=for-the-badge" />
<img src="https://img.shields.io/badge/Documentation-Learning-purple?style=for-the-badge" />
</p>

A practical networking command reference for NOC Engineers, Network Engineers, and IT Support professionals.

📌 1. Windows Networking Commands
Command	Purpose
ipconfig	View IP configuration
ipconfig /all	Detailed network information
ipconfig /flushdns	Clear DNS cache
ipconfig /release	Release DHCP IP
ipconfig /renew	Renew DHCP IP
ping 8.8.8.8	Test connectivity
tracert google.com	Trace network route
nslookup google.com	Check DNS resolution
netstat -ano	View network connections
arp -a	View ARP table
hostname	Display computer name
🐧 2. Linux Networking Commands
Command	Purpose
ip addr	View IP addresses
ip route	View routing table
ping 8.8.8.8	Test connectivity
traceroute google.com	Trace network route
nslookup google.com	DNS lookup
ss -tuln	View listening ports
ip neigh	View neighbor table
hostname -I	Display IP addresses
ip link	View network interfaces
🔍 3. DNS Troubleshooting

DNS converts domain names into IP addresses.

Useful commands:

bash
nslookup google.com

bash
ipconfig /flushdns

bash
nslookup google.com 8.8.8.8


Common DNS issues:

DNS server not responding
Domain name resolution failure
Incorrect DNS configuration
DNS timeout
📡 4. Important Networking Protocols
Protocol	Port	Purpose
HTTP	80	Web traffic
HTTPS	443	Secure web traffic
DNS	53	Domain resolution
SSH	22	Secure remote access
FTP	21	File transfer control
DHCP	67/68	IP assignment
SMTP	25	Email transfer
SIP	5060	VoIP signaling
SIP TLS	5061	Secure SIP signaling
RDP	3389	Remote desktop
☎️ 5. Common SIP Response Codes
Code	Meaning
100	Trying
180	Ringing
183	Session Progress
200	OK
401	Unauthorized
403	Forbidden
404	Not Found
408	Request Timeout
480	Temporarily Unavailable
486	Busy Here
500	Server Internal Error
503	Service Unavailable
🚨 6. Basic NOC Troubleshooting Checklist
Check physical network connectivity.
Verify IP address configuration.
Check default gateway.
Test local gateway connectivity.
Test external IP connectivity.
Verify DNS resolution.
Check network route.
Check packet loss and latency.
Review relevant device or service logs.
Document the incident and resolution.
🛠️ 7. Common Network Issues
Issue	Initial Troubleshooting
No Internet	Check gateway and connectivity
DNS Failure	Use nslookup
High Latency	Check ping response
Packet Loss	Investigate network path
IP Conflict	Check IP configuration
VoIP Call Failure	Check SIP signaling and logs
Network Interface Down	Check interface status
DHCP Failure	Verify DHCP configuration
🎯 8. My Learning Roadmap
Networking Fundamentals
TCP/IP and OSI Model
Cisco Routing and Switching
VoIP and SIP Troubleshooting
Linux Administration
Network Monitoring
Python Network Automation
Cloud and DevOps Fundamentals
👨‍💻 Author

Deepak Patidar

GitHub: Deepakpatidar08

Interested in NOC Operations, Networking, VoIP, Linux, Cloud and DevOps.

⭐ If you find this reference useful, feel free to star the repository.

Learning networking one command at a time.
