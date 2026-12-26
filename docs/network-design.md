# Network Design

Domain: company.internal

| VLAN | Name    | Network         | Gateway      | Addresses      |
|------|---------|-----------------|--------------|----------------|
| 10   | Servers | 192.168.10.0/24 | 192.168.10.1 | Server: .10    |
| 20   | HR      | 192.168.20.0/24 | 192.168.20.1 | DHCP .50-.200  |
| 30   | Finance | 192.168.30.0/24 | 192.168.30.1 | DHCP .50-.200  |
| 40   | IT      | 192.168.40.0/24 | 192.168.40.1 | DHCP .50-.200  |

```mermaid
graph TD
  NET[Internet] --> FW[Router / Firewall]
  FW --> SW[Layer 3 Switch with DHCP relay]
  SW --> S[VLAN 10: Server 192.168.10.10<br/>DNS, DHCP, Web, Files]
  SW --> HR[VLAN 20: HR]
  SW --> FIN[VLAN 30: Finance]
  SW --> IT[VLAN 40: IT]
```
