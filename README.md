# SOC V4 | Enterprise Network Redesign
**Scope of this repository:** overview and entry point for the V4 network redesign. Module-level documentation (firewall policy, server and endpoint migration, validation, PDF briefs) is in [SOC Lab Network Segmentation](https://github.com/quanghuy22021801/soc-lab-network-segmentation). Both repositories use the same 20 screenshots.

**pfSense segmentation · centralized routing and NAT · controlled migration · SOC/PAM continuity**

> Incremental network upgrade of an existing VMware SOC home lab (V1–V3 and JumpServer PAM). This release records the 30 November 2026 migration checkpoint. It is not a replacement for historical evidence and does not claim completed end-to-end SOC regression or PAM log integration.

## Overview

The previous lab shared a subnet between Wazuh and both endpoints, while auxiliary VMware NAT adapters offered alternate network paths. I separated workstation, application, monitoring, privileged management, security testing and administrator traffic into dedicated networks, using pfSense as the central inter-zone router and firewall. Wazuh, JumpServer and Kali retain their original service IPs; only Ubuntu and Windows change addresses.

| Design choice | Engineering outcome |
|---|---|
| Dedicated security zones | Inter-zone connections traverse pfSense; smaller trust boundaries |
| Single active uplink on guest VMs | Removes the observed alternate NAT route on migrated guests |
| Preserve SIEM address | Reduces changes to agent enrollment, API access and AI–SOC workflows |
| Host/port aliases | One controlled update for multiple dependent policies |
| Scoped rules instead of allow-any | New APP_SERVER and USER policies are designed around required services |
| Staged migration | Network first, application bindings and regression afterward |

## Target architecture

![SOC V4 network architecture](architecture/topology.svg)

Each VMnet represents a separate Layer-2 segment and a dedicated pfSense interface. VLAN identifiers are logical naming conventions in this lab, **not evidence of IEEE 802.1Q tagging**. VMware NAT remains on pfSense WAN; guest VMs use their internal pfSense gateway. The physical Windows host keeps its own Wi-Fi Internet gateway and uses persistent routes through ADMIN for lab subnets. Same-zone traffic is not automatically inspected by pfSense.

| Zone | Subnet | pfSense gateway | Asset |
|---|---|---|---|
| SOC | 10.10.10.0/24 | 10.10.10.254 | Wazuh 10.10.10.10 |
| SEC_TEST | 10.10.20.0/24 | 10.10.20.1 | Kali 10.10.20.40 |
| APP_SERVER | 10.10.30.0/24 | 10.10.30.1 | Ubuntu 10.10.30.20 |
| PAM_MGMT | 10.10.40.0/24 | 10.10.40.1 | JumpServer 10.10.40.10 |
| USER | 10.10.50.0/24 | 10.10.50.1 | Windows 10.10.50.30 |
| ADMIN | 192.168.210.0/24 | 192.168.210.254 | Physical admin host 192.168.210.1 |

## Implementation checkpoint

| Milestone | Status | Evidence |
|---|---|---|
| VMnet separation, NAT and aliases | Observed | [E02–E05](evidence/README.md) |
| Seven pfSense interfaces | Reported; partial capture | [E16](evidence/configuration/e16-app-user-interface-assignment.png) |
| ADMIN management policy and routing | Policy observed; routes instructed | [E14](evidence/configuration/e14-admin-rules-corrected.png), [transcript](evidence/observations.md) |
| Wazuh network migration | Route, DNS and HTTPS observed in transcript | [E07–E08](evidence/README.md), [transcript](evidence/observations.md) |
| Ubuntu network migration | Address/routing observed; SSH and Internet reported successful | [E12–E15](evidence/README.md) |
| Windows network migration | Address/routing and DNS observed; old routes shown | [E17](evidence/configuration/e17-windows-routing-dns.png) |
| JumpServer network | Policy observed; final NIC/route output not supplied | [E18](evidence/configuration/e18-pam-mgmt-rules.png) |
| Kali network migration | Route observed; DNS fix reported | [E19–E20](evidence/README.md) |
| Final SOC/USER/SEC_TEST hardening | Pending | [Firewall plan](policies/firewall-policy.md) |
| Application migration and V1–V3 regression | Pending | [Regression matrix](validation/regression-matrix.csv) |
| pfSense and JumpServer log integration | Pending in V4 | [Logging plan](docs/centralized-logging.md) |

## Selected evidence

### 1. Virtual network segmentation
![VMware networks](evidence/configuration/e02-vmnet-final.png)
Six internal segments use distinct subnets; the ADMIN host adapter is retained and WAN DHCP remains enabled. The initial mistaken SEC_TEST label is preserved separately as debug evidence.

### 2. Centralized WAN NAT
![Automatic outbound NAT](evidence/configuration/e03-outbound-nat.png)
The generated WAN rules include the new APP_SERVER and USER networks, without introducing inter-zone NAT.

### 3. Least-privilege network policy
![APP_SERVER rules](evidence/configuration/e13-app-server-rules.png)
The application segment is configured for DNS, time synchronization, Wazuh agent communication and HTTP/S egress. Rules are configuration evidence, not a demonstration that every permitted service is active.

![ADMIN rules](evidence/configuration/e14-admin-rules-corrected.png)
Administrative SSH, dashboard and API paths are defined by asset aliases. The erroneous SIEM source from the earlier screenshot has been corrected.

### 4. Linux and Windows migration
![Ubuntu routing after migration](evidence/configuration/e12-ubuntu-routing-after.png)
Ubuntu uses `10.10.30.20` through `10.10.30.1`, with the old NAT and Suricata physical adapters down. Docker bridge networks remain intact.

![Windows routing and DNS](evidence/configuration/e17-windows-routing-dns.png)
Windows uses the USER gateway and resolves DNS; the screenshot also records two obsolete persistent routes that require cleanup verification.

### 5. Privileged access zone
![PAM firewall policy](evidence/configuration/e18-pam-mgmt-rules.png)
JumpServer retains its own segment and scoped SSH/RDP access to managed assets. The asset addresses and actual PAM sessions still require regression verification.

## Repository navigation

- [Architecture, migration and IP plan](architecture/README.md) · [IP inventory CSV](architecture/ip-plan.csv)
- [Step-by-step migration runbook](docs/migration-runbook.md) · [network configuration examples](configs/README.md)
- [Firewall policy and cleanup](policies/firewall-policy.md) · [machine-readable rule matrix](policies/firewall-matrix.csv)
- [V1–V3/PAM dependency and regression plan](validation/README.md) · [test matrix](validation/regression-matrix.csv)
- [Centralized logging and PAM integration plan](docs/centralized-logging.md)
- [Evidence gallery, provenance and outstanding captures](evidence/README.md) · [SHA-256 register](evidence/index.csv)
- [Vietnamese handover](START-HERE-VI.md)

## Engineering boundaries

The original SOC V1–V3 detections, historical screenshots, SQLite data, agent identities and PAM authorization records are not rewritten by this repository. This is a documentation-only V4 addendum, not an export of the live appliance configuration. Some application listeners still use historical addresses; the legacy Suricata NIC is disabled. Anti-bypass is not asserted beyond the observed topology changes, and the final default-deny policy still needs validation. No fresh attack results, live alert IDs or PAM-SIEM integration are fabricated.
