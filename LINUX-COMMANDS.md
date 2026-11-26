
# 🐧 Linux Networking Commands Guide

A practical Linux networking command reference for NOC Engineers, Network Engineers, and IT Support professionals.

## 1. Basic Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls -l` | List files and directories |
| `cd /home` | Change directory |
| `mkdir test` | Create directory |
| `clear` | Clear terminal |
| `whoami` | Display current user |
| `hostname` | Display system hostname |
| `date` | Display date and time |

## 2. IP Configuration Commands

| Command | Purpose |
|---|---|
| `ip addr` | Display IP addresses |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ip -br addr` | Show brief IP information |
| `hostname -I` | Display system IP addresses |

**Example:**

```bash
ip addr
```

## 3. Connectivity Troubleshooting

| Command | Purpose |
|---|---|
| `ping 8.8.8.8` | Test connectivity |
| `ping -c 5 8.8.8.8` | Send 5 ping requests |
| `traceroute google.com` | Trace network route |
| `tracepath google.com` | Trace network path |
| `mtr google.com` | Monitor route and latency |

**Example:**

```bash
ping -c 5 8.8.8.8
```

## 4. DNS Troubleshooting

| Command | Purpose |
|---|---|
| `nslookup google.com` | DNS lookup |
| `dig google.com` | Detailed DNS query |
| `getent hosts google.com` | Resolve hostname |
| `resolvectl status` | Check DNS configuration |

**Example:**

```bash
nslookup google.com
```

## 5. Network Connections and Ports

| Command | Purpose |
|---|---|
| `ss -tuln` | Display listening ports |
| `ss -tunap` | Display TCP/UDP connections |
| `ip neigh` | Display neighbor table |
| `lsof -i` | View network-related processes |
| `hostname -I` | Display IP addresses |

**Example:**

```bash
ss -tuln
```

## 6. Network Interface Monitoring

| Command | Purpose |
|---|---|
| `ip link show` | Display interfaces |
| `ip -s link` | Display interface statistics |
| `ethtool eth0` | Display interface details |
| `ethtool -S eth0` | Display interface statistics |
| `cat /proc/net/dev` | Display network device statistics |

Note: Replace `eth0` with your actual interface name. Some commands require ethtool to be installed.

## 7. Linux System Monitoring

| Command | Purpose |
|---|---|
| `top` | Monitor processes |
| `free -h` | Check memory usage |
| `df -h` | Check disk usage |
| `uptime` | Check system uptime |
| `journalctl -xe` | Review system logs |
| `systemctl status` | Check service status |

## 8. Common NOC Troubleshooting Scenarios

### Scenario 1: Internet Not Working

1. Run `ip addr`.
2. Check IP configuration.
3. Run `ip route`.
4. Ping the default gateway.
5. Ping `8.8.8.8`.
6. Test DNS using `nslookup google.com`.

### Scenario 2: DNS Not Working

1. Run `resolvectl status`.
2. Check DNS server configuration.
3. Run `nslookup google.com`.
4. Check system DNS logs if needed.

### Scenario 3: High Latency

1. Run `ping -c 20 8.8.8.8`.
2. Check packet loss.
3. Check average latency.
4. Run `traceroute 8.8.8.8`.
5. Investigate the network path.

### Scenario 4: Network Interface Down

1. Run `ip link`.
2. Identify the affected interface.
3. Check interface status.
4. Review system logs.
5. Follow approved network recovery procedures.

## 9. Common Linux Networking Terms

| Term | Meaning |
|---|---|
| IP Address | Logical network address |
| Interface | Network connection device |
| Gateway | Network exit point |
| DNS | Domain Name System |
| Routing Table | Network path information |
| Latency | Network response delay |
| Packet Loss | Packets failing to reach destination |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |

## 10. Important Notes

- Some commands require administrator privileges.
- `sudo` should only be used when authorized.
- Some commands may require additional packages.
- Interface names vary between Linux systems.
- A failed ping does not always mean a server is offline.
- Always document troubleshooting results.

## 11. Useful Documentation

- https://man7.org/linux/man-pages/
- https://www.kernel.org/doc/

## 👨‍💻 Author

**Deepak Patidar**

GitHub: https://github.com/Deepakpatidar08

Career Focus: NOC Engineering | Networking | VoIP | Cloud & DevOps

---

*Learning Linux and networking one command at a time.*
