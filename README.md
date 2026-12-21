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
![FortiGate Network Topology](network-topology.png)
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
## Project Screenshots

### 1. FortiGate Dashboard
![FortiGate Dashboard](screenshots/01_FortiGate_Dashboard.png)

### 2. Network Interfaces
![Network Interfaces](screenshots/02_Network_Interfaces.png)

### 3. Firewall Policies
![Firewall Policies](screenshots/03_Firewall_Policies.png)

### 4. Web Filter Profile
![Web Filter Profile](screenshots/04_Web_Filter_Profile.png)

### 5. Web Filter Block Test
![Web Filter Block Test](screenshots/05_Web_Filter_Block_Test.png)

### 6. Application Control Profile
![Application Control Profile](screenshots/06_Application_Control_Profile.png)

### 7. Application Control Logs
![Application Control Logs](screenshots/07_Application_Control_Logs.png)

### 8. IPS Profile
![IPS Profile](screenshots/08_IPS_Profile.png)

### 9. Antivirus Profile
![Antivirus Profile](screenshots/09_Antivirus_Profile.png)

### 10. SSL Inspection Profile
![SSL Inspection Profile](screenshots/10_SSL_Inspection_Profile.png)

### 11. EICAR Antivirus Block Test
![EICAR Antivirus Block Test](screenshots/11_EICAR_Antivirus_Block_Test.png)

### 12. Antivirus Security Logs
![Antivirus Security Logs](screenshots/12_Antivirus_Security_Logs.png)

### 13. DMZ to LAN Deny Logs
![DMZ to LAN Deny Logs](screenshots/13_DMZ_to_LAN_Deny_Logs.png)

### 14. Network Topology
![Network Topology](screenshots/14_Network_Topology_Interfaces.png)

## Presentation

The complete project presentation is available in the `presentation` folder.

## Conclusion

This project provided practical experience in network security, firewall administration, traffic filtering, network segmentation, and security log monitoring using FortiGate Firewall.
