
# ☎️ SIP & VoIP Troubleshooting Guide

A practical SIP troubleshooting reference for NOC Engineers, VoIP Engineers, and IT Support professionals.

## 1. What is SIP?

SIP stands for Session Initiation Protocol.

It is used to establish, manage, and terminate communication sessions such as VoIP calls.

SIP handles call signaling, while RTP generally carries the actual audio and video media.

## 2. Important SIP Ports

| Protocol | Port | Purpose |
|---|---:|---|
| SIP UDP | 5060 | SIP signaling |
| SIP TCP | 5060 | SIP signaling |
| SIP TLS | 5061 | Secure SIP signaling |
| RTP | Configurable range | Audio / media traffic |
| RTCP | Configurable range | Media quality feedback |

Note: RTP and RTCP port ranges depend on the VoIP platform configuration.

## 3. Important SIP Response Codes

### 1xx – Provisional Responses

| Code | Meaning |
|---|---|
| 100 | Trying |
| 180 | Ringing |
| 183 | Session Progress |

### 2xx – Successful Responses

| Code | Meaning |
|---|---|
| 200 | OK |

### 3xx – Redirection Responses

| Code | Meaning |
|---|---|
| 300 | Multiple Choices |
| 301 | Moved Permanently |
| 302 | Moved Temporarily |

### 4xx – Client Error Responses

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 408 | Request Timeout |
| 480 | Temporarily Unavailable |
| 486 | Busy Here |
| 487 | Request Terminated |
| 488 | Not Acceptable Here |

### 5xx – Server Error Responses

| Code | Meaning |
|---|---|
| 500 | Server Internal Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Server Time-out |

### 6xx – Global Failure Responses

| Code | Meaning |
|---|---|
| 600 | Busy Everywhere |
| 603 | Decline |

## 4. Basic SIP Call Flow

A simplified successful SIP call:

1. Caller sends INVITE.
2. Server responds with 100 Trying.
3. Destination sends 180 Ringing.
4. Destination answers with 200 OK.
5. Caller sends ACK.
6. RTP media communication begins.
7. BYE terminates the call.
8. 200 OK confirms call termination.

Example:

```text
Caller                  SIP Server                 Receiver
  |                          |                         |
  |-------- INVITE --------->|                         |
  |<------- 100 Trying ------|                         |
  |                          |-------- INVITE -------->|
  |                          |<------- 180 Ringing ----|
  |<------- 180 Ringing -----|                         |
  |                          |<------- 200 OK ---------|
  |<---------- 200 OK -------|                         |
  |----------- ACK --------->|------------------------>|
  |                          |                         |
  |<=============== RTP MEDIA ========================>|
  |                          |                         |
  |----------- BYE --------->|------------------------>|
  |<---------- 200 OK -------|<------- 200 OK ---------|
```

Note: This is a simplified call flow. Actual signaling depends on the SIP architecture and network configuration.

## 5. Common SIP Troubleshooting Scenarios

### Scenario 1: Call Not Connecting

Possible checks:

- Verify caller and receiver details.
- Check SIP registration status.
- Review INVITE request.
- Check SIP server response.
- Verify routing and dial plan.
- Review authentication errors.

### Scenario 2: One-Way Audio

Possible causes:

- RTP traffic blocked.
- Firewall restrictions.
- Incorrect NAT configuration.
- Incorrect SDP media address.
- Media routing issues.

Troubleshooting:

1. Check SIP call signaling.
2. Review SDP information.
3. Verify RTP traffic in an authorized packet capture.
4. Check firewall and NAT configuration.
5. Verify media gateway settings.

### Scenario 3: No Audio

Possible causes:

- RTP packets not reaching destination.
- Incorrect media configuration.
- Firewall blocking media traffic.
- Codec incompatibility.

Checks:

- Verify SDP negotiation.
- Check RTP packet flow.
- Verify supported codecs.
- Review media gateway logs.

### Scenario 4: Call Drops

Possible causes:

- Network connectivity issue.
- SIP session timeout.
- Session timer mismatch.
- Server or gateway failure.
- Unexpected BYE or error response.

Checks:

1. Review complete SIP call trace.
2. Identify the last successful SIP message.
3. Check BYE and error responses.
4. Review network and server logs.
5. Correlate the call drop timestamp.

### Scenario 5: SIP 403 Forbidden

Possible causes:

- Authentication or authorization failure.
- Calling restrictions.
- Incorrect user permissions.
- Provider policy restrictions.

Check SIP response details and authorized account configuration.

## 6. SIP Troubleshooting Checklist

- [ ] Verify SIP registration.
- [ ] Check SIP server availability.
- [ ] Verify INVITE request.
- [ ] Review SIP response codes.
- [ ] Check authentication.
- [ ] Verify dial plan and routing.
- [ ] Review SDP information.
- [ ] Check RTP media flow.
- [ ] Verify firewall and NAT settings.
- [ ] Review SIP server logs.
- [ ] Document findings and resolution.

## 7. Useful VoIP Troubleshooting Tools

| Tool | Purpose |
|---|---|
| Wireshark | Analyze SIP and RTP packets |
| sngrep | View SIP call flows |
| SIP Server Logs | Review signaling events |
| Ping | Test network connectivity |
| Traceroute | Investigate network path |
| Nslookup | Verify DNS resolution |

## 8. Important VoIP Terms

| Term | Meaning |
|---|---|
| SIP | Session Initiation Protocol |
| RTP | Real-time Transport Protocol |
| RTCP | RTP Control Protocol |
| SDP | Session Description Protocol |
| INVITE | Initiates a SIP session |
| ACK | Confirms final INVITE response |
| BYE | Terminates an established session |
| REGISTER | Registers SIP endpoint |
| NAT | Network Address Translation |
| Codec | Encodes and decodes audio |
| DTMF | Dual-Tone Multi-Frequency |

## 9. Useful Documentation

- https://www.rfc-editor.org/rfc/rfc3261
- https://www.rfc-editor.org/rfc/rfc3550
- https://www.wireshark.org/docs/

## 👨‍💻 Author

**Deepak Patidar**

GitHub: https://github.com/Deepakpatidar08

Career Focus: NOC Engineering | Networking | VoIP | Cloud & DevOps

---

*Learning SIP, VoIP, and network troubleshooting one concept at a time.*
