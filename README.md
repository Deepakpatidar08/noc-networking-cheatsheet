
# 🌐 NOC Engineer Networking Cheat Sheet

![Networking](https://img.shields.io/badge/Networking-Professional-blue?style=for-the-badge)
![NOC](https://img.shields.io/badge/NOC-Operations-green?style=for-the-badge)
![VoIP](https://img.shields.io/badge/VoIP-SIP-orange?style=for-the-badge)

A practical networking command reference for NOC Engineers and Network Engineers.

---

## 1. Windows Networking Commands

| Command | Purpose |
|---|---|
| `ipconfig` | View IP configuration |
| `ipconfig /all` | Detailed IP information |
| `ipconfig /flushdns` | Clear DNS cache |
| `ipconfig /renew` | Renew IP address |
| `ping 8.8.8.8` | Test connectivity |
| `tracert google.com` | Trace network route |
| `nslookup google.com` | DNS lookup |
| `netstat -ano` | View network connections |
| `arp -a` | View ARP table |

## 2. Linux Networking Commands

| Command | Purpose |
|---|---|
| `ip addr` | View IP addresses |
| `ip route` | View routing table |
| `ping 8.8.8.8` | Test connectivity |
| `traceroute google.com` | Trace network route |
| `ss -tuln` | View listening ports |
| `ip neigh` | View neighbor table |
| `hostname -I` | Display IP addresses |

## 3. DNS Troubleshooting

DNS converts domain names into IP addresses.

**Useful commands:**

```cmd
nslookup google.com
ipconfig /flushdns
nslookup google.com 8.8.8.8
```

**Common DNS issues:**
- DNS server not responding
- Domain resolution failure
- Incorrect DNS configuration
- DNS timeout

## 4. Important Networking Protocols

| Protocol | Port | Purpose |
|---|---:|---|
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Secure web traffic |
| DNS | 53 | Domain resolution |
| SSH | 22 | Secure remote access |
| DHCP | 67/68 | IP assignment |
| SIP | 5060 | VoIP signaling |
| SIP TLS | 5061 | Secure SIP signaling |
| RDP | 3389 | Remote desktop |

## 5. Common SIP Response Codes

| Code | Meaning |
|---|---|
| 100 | Trying |
| 180 | Ringing |
| 183 | Session Progress |
| 200 | OK |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 408 | Request Timeout |
| 480 | Temporarily Unavailable |
| 486 | Busy Here |
| 500 | Server Internal Error |
| 503 | Service Unavailable |

## 6. NOC Troubleshooting Checklist

- [ ] Check physical connectivity.
- [ ] Verify IP configuration.
- [ ] Check default gateway.
- [ ] Test gateway connectivity.
- [ ] Test external connectivity.
- [ ] Verify DNS resolution.
- [ ] Check packet loss and latency.
- [ ] Review network device logs.
- [ ] Document incidents and resolutions.

## 7. Common Network Issues

| Issue | Initial Troubleshooting |
|---|---|
| No Internet | Check gateway |
| DNS Failure | Use nslookup |
| High Latency | Check ping |
| Packet Loss | Investigate network path |
| IP Conflict | Check IP configuration |
| VoIP Failure | Check SIP signaling |
| DHCP Failure | Verify DHCP configuration |

## 8. My Learning Roadmap

- Networking Fundamentals
- TCP/IP and OSI Model
- Cisco Routing and Switching
- VoIP and SIP Troubleshooting
- Linux Administration
- Network Monitoring
- Python Automation
- Cloud and DevOps

---

## Author

**Deepak Patidar**

GitHub: [Deepakpatidar08](https://github.com/Deepakpatidar08)

Interested in NOC Operations, Networking, VoIP, Linux, Cloud and DevOps.

⭐ Learning networking one command at a time.
