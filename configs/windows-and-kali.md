# Guest static addressing

| Setting | Windows Endpoint | Kali | JumpServer (retained) |
|---|---|---|---|
| VMnet | VLAN50_USER | VLAN20_SEC_TEST | VLAN40_PAM_MGMT |
| IPv4 | 10.10.50.30/24 | 10.10.20.40/24 | 10.10.40.10/24 |
| Gateway | 10.10.50.1 | 10.10.20.1 | 10.10.40.1 |
| DNS | 10.10.50.1 | 10.10.20.1 | 10.10.40.1 |

Windows: `ncpa.cpl` → Ethernet → Properties → Internet Protocol Version 4 (TCP/IPv4). Use static settings. Remove old persistent routes only after checking the current route table. Kali: NetworkManager active eth1 connection; check `nmcli connection show --active`. JumpServer: no change if existing configuration matches; final guest output outstanding.
