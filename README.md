# Enterprise Network Security Implementation Using FortiGate Firewall

## About the Project

This project demonstrates a virtual network security lab built using VMware Workstation and FortiGate Firewall. The main goal was to configure network interfaces, create firewall policies, apply security profiles, and test network traffic control.

## Tools Used

- VMware Workstation
- FortiGate Firewall VM 8.0.3
- Windows 10
- Kali Linux

## Network Architecture

The lab contains three network zones:

- **WAN:** Internet connectivity.
- **LAN:** Internal Windows 10 network.
- **DMZ:** Separate Kali Linux network.

FortiGate controls communication between these network zones.

## Security Features Implemented

- **Firewall Policies:** Configured traffic rules between WAN, LAN, and DMZ.
- **NAT:** Enabled internet access for LAN and DMZ networks.
- **Web Filtering:** Blocked access to `neverssl.com`.
- **Application Control:** Configured Peer-to-Peer and Proxy categories to Block, with other categories set to Monitor.
- **Intrusion Prevention System (IPS):** Configured High and Critical signature filters with blocking and packet logging.
- **Antivirus:** Detected and blocked the EICAR antivirus test file.
- **DMZ Isolation:** Verified that traffic from DMZ to LAN was denied.
- **SSL Deep Inspection:** Configured deep inspection and trusted the Fortinet CA certificate in Firefox.

## Testing and Results

| Test | Result |
|---|---|
| Web Filtering | HTTP 403 Forbidden |
| Application Control | Application traffic identified and logged |
| IPS | Profile configured; no live detection event observed |
| Antivirus | EICAR test file blocked |
| DMZ Isolation | Denied traffic verified in FortiGate logs |
| SSL Inspection | Configured and tested |

## Project Screenshots

Screenshots of the firewall configuration, security profiles, and practical tests are available in the `screenshots` folder.

## Presentation

The complete project presentation is available in the `presentation` folder.

## Conclusion

This project provided practical experience in network security, firewall administration, traffic filtering, network segmentation, and security log monitoring using FortiGate Firewall.
