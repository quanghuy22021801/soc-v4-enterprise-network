# Architecture and addressing

## Before vs after

| Component | Before | V4 target | Migration decision |
|---|---|---|---|
| pfSense | WAN, LAN, OPT1, ADMIN, PAM_MGMT | Same plus APP_SERVER, USER | Preserve existing assignments; add interfaces |
| Wazuh | 10.10.10.10 + auxiliary NAT | 10.10.10.10 only | Stable Manager/Indexer endpoint |
| Ubuntu | 10.10.10.20 + NAT + disconnected test NIC | 10.10.30.20 | Move server to APP_SERVER |
| Windows | 10.10.10.30 + auxiliary paths | 10.10.50.30 | Separate employee endpoint |
| JumpServer | 10.10.40.10 | Same | Keep PAM segment |
| Kali | 10.10.20.40 + auxiliary NICs | Same address; SEC_TEST uplink | Maintain test source |
| Admin physical host | VMnet host access / old NAT paths | 192.168.210.1 | Route lab traffic via pfSense ADMIN |

![Topology](topology.svg)

The diagram shows the target topology, not every completed service connection. All six subnets are directly connected to pfSense. No internal static routes are needed on pfSense; guests use their zone gateway. The administrator has a separate default gateway for ordinary Internet access. Automatic WAN NAT translates permitted outbound flows, not internal traffic. The WAN is itself behind VMware NAT (double NAT for guest Internet traffic in this lab).

## VMnet naming

| Network | VMware slot (observed or planned) | Host adapter | DHCP |
|---|---|---|---|
| VLAN10_SOC | VMnet2 (initial mapping; verify) | Off | Off |
| VLAN20_SEC_TEST | VMnet3 (corrected from mistaken VMnet10) | Off | Off |
| VLAN30_APP_SERVER | VMnet7 (planned mapping) | Off | Off |
| VLAN40_PAM_MGMT | VMnet6 (initial mapping; verify) | Off | Off |
| VLAN50_USER | VMnet9 (planned mapping) | Off | Off |
| VLAN210_ADMIN | VMnet11 (observed Windows route) | On | Off |
| VMnet8 | VMnet8 | Off in project screenshot | On |

VMnet1, VMnet5 and VMnet10 are outside the scoped six-zone lab; leave their existing use alone. The Virtual Network Editor capture shows truncated network names, so slot assignments not independently verified in a full adapter capture are labeled planned or initial. Identify adapter assignments by MAC address, not solely by index. The new pfSense mapping shown in E16 is APP_SERVER `em5`, USER `em6`.

## Security considerations

- The user zone is for employee endpoints, not Windows application servers. A future AD/DNS service requires a dedicated identity design and domain-aware DNS policy.
- The SEC_TEST network is isolated from PAM and contains intentionally authorized tests only. Case-specific flows must be enabled on demand and scoped by destination and service.
- Single-NIC design removes an alternate guest uplink; Docker bridge interfaces are still expected. East-west traffic within one segment and Docker-local traffic may bypass pfSense inspection.
- Direct ADMIN SSH maintenance is an intentional exception to PAM traversal. It is not proof of complete anti-bypass. Production privileged access requires additional identity/host controls, access review, and a documented emergency route.
- Network IDs in names represent design intent. A physical enterprise deployment could use a managed switch and 802.1Q trunk; the lab implements separate virtual switches instead.
