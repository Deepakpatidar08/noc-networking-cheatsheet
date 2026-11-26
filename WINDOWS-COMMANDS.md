
# 🖥️ Windows Networking Commands Guide

A practical Windows networking command reference for NOC Engineers, Network Engineers, and IT Support professionals.

## 1. IP Configuration Commands

| Command | Description |
|---|---|
| `ipconfig` | Display IP configuration |
| `ipconfig /all` | Show detailed network information |
| `ipconfig /release` | Release DHCP IP address |
| `ipconfig /renew` | Renew DHCP IP address |
| `ipconfig /flushdns` | Clear DNS cache |
| `ipconfig /displaydns` | Display DNS cache |

**Example:**

```cmd
ipconfig /all
```

Use this command to check:
- IPv4 address
- Subnet mask
- Default gateway
- DNS servers
- MAC address

## 2. Connectivity Troubleshooting

| Command | Description |
|---|---|
| `ping 127.0.0.1` | Test local TCP/IP stack |
| `ping 8.8.8.8` | Test external IP connectivity |
| `ping google.com` | Test DNS and connectivity |
| `ping -n 10 8.8.8.8` | Send 10 ping requests |
| `tracert google.com` | Trace network path |
| `pathping google.com` | Analyze path latency and packet loss |

**Example:**

```cmd
ping -n 10 8.8.8.8
```

Check:
- Packets sent
- Packets received
- Packet loss percentage
- Average response time

## 3. DNS Troubleshooting

| Command | Description |
|---|---|
| `nslookup google.com` | Resolve domain name |
| `nslookup google.com 8.8.8.8` | Query specific DNS server |
| `ipconfig /flushdns` | Clear DNS cache |
| `ipconfig /displaydns` | View cached DNS records |

**Example:**

```cmd
nslookup google.com
```

Use this when:
- Websites are not opening.
- DNS server is not responding.
- Domain resolution is failing.

## 4. Network Connections

| Command | Description |
|---|---|
| `netstat -an` | Show all connections and listening ports |
| `netstat -ano` | Show connections with process IDs |
| `netstat -r` | Display routing table |
| `netstat -e` | Display Ethernet statistics |
| `netstat -s` | Display protocol statistics |

**Example:**

```cmd
netstat -ano
```

Find the process ID associated with a connection:

```cmd
tasklist /FI "PID eq 1234"
```

Replace `1234` with the actual PID.

## 5. ARP and Routing Commands

| Command | Description |
|---|---|
| `arp -a` | Display ARP cache |
| `route print` | Display routing table |
| `getmac` | Display MAC addresses |
| `hostname` | Display computer name |

**Example:**

```cmd
route print
```

Use these commands to investigate:
- Gateway issues
- Routing problems
- MAC address information
- Local network connectivity

## 6. PowerShell Networking Commands

| Command | Description |
|---|---|
| `Get-NetAdapter` | Display network adapters |
| `Get-NetIPConfiguration` | Show IP configuration |
| `Get-NetIPAddress` | Display IP addresses |
| `Get-NetRoute` | Display routing information |
| `Get-DnsClientServerAddress` | Display DNS servers |
| `Get-NetTCPConnection` | Display TCP connections |
| `Test-NetConnection google.com` | Test network connectivity |
| `Resolve-DnsName google.com` | Resolve DNS records |

**Example:**

```powershell
Get-NetAdapter
```

Test a specific TCP port:

```powershell
Test-NetConnection google.com -Port 443
```

## 7. Important NOC Troubleshooting Scenarios

### Scenario 1: Internet Not Working

1. Run `ipconfig /all`.
2. Verify IP address and gateway.
3. Ping the default gateway.
4. Ping `8.8.8.8`.
5. Run `nslookup google.com`.

### Scenario 2: DNS Not Working

1. Run `ipconfig /all`.
2. Check configured DNS servers.
3. Run `nslookup google.com`.
4. Compare results using another authorized DNS server.
5. Clear DNS cache if appropriate.

### Scenario 3: High Latency

1. Run `ping -n 20 8.8.8.8`.
2. Check average latency.
3. Check packet loss.
4. Run `tracert 8.8.8.8`.
5. Investigate the network path.

### Scenario 4: Application Port Connectivity Issue

1. Identify the destination server.
2. Confirm the required TCP port.
3. Run `Test-NetConnection`.
4. Check firewall and service status.
5. Document the results.

## 8. Common Networking Terms

| Term | Meaning |
|---|---|
| IP Address | Logical network address |
| MAC Address | Hardware network address |
| DNS | Domain Name System |
| DHCP | Dynamic Host Configuration Protocol |
| Gateway | Network exit point |
| Latency | Network response delay |
| Packet Loss | Packets that fail to reach destination |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| ARP | Address Resolution Protocol |

## 9. Important Notes

- Some commands require Administrator privileges.
- A failed ping does not always mean a device is offline.
- Firewalls may block ICMP traffic.
- High latency should be investigated using multiple network measurements.
- Always take authorization before troubleshooting production infrastructure.
- Avoid changing network settings without approval.

## 10. Useful Microsoft Documentation

- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands
- https://learn.microsoft.com/en-us/powershell/module/nettcpip/

## 👨‍💻 Author

**Deepak Patidar**

GitHub: https://github.com/Deepakpatidar08

Career Focus: NOC Engineering | Networking | VoIP | Cloud & DevOps

---

*Documenting practical networking knowledge, one command at a time.*
