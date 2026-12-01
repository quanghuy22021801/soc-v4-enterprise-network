# Network migration runbook

This is a reconstruction of the 30 November implementation and outstanding actions, not a script to apply indiscriminately. Run each change from the VM console and validate before moving on. The operator chose to skip a new backup/snapshot during this session; a production migration should have a rollback plan and an independently stored configuration backup. The old disconnected NICs and disabled files allow limited recovery, not a tested restore.

## N01 — pfSense and VMware

**Purpose:** Establish isolated Layer-2 zones before moving workloads.

1. Rename existing custom VMnets according to their actual subnet. Correct SEC_TEST to VMnet3 / 10.10.20.0/24; do not change the unrelated 192.168.10.0/24 VMnet10.
2. Create APP_SERVER 10.10.30.0/24 and USER 10.10.50.0/24. Disable VMware DHCP and host adapters on the internal workload segments. Keep the ADMIN host adapter and VMware DHCP on WAN.
3. Add two pfSense NICs to existing five; match the MAC addresses before assignment. Set APP_SERVER `10.10.30.1/24`, USER `10.10.50.1/24`, static IPv4, no upstream gateway on either internal interface. Keep existing WAN, LAN/SOC, SEC_TEST, ADMIN and PAM_MGMT addresses.
4. Verify interfaces and routes, then retain **Firewall → NAT → Outbound → Automatic outbound NAT rule generation**. E03 shows all six internal source subnets.

**Expected:** No existing network is overwritten. Evidence: [E02](../evidence/configuration/e02-vmnet-final.png), [E03](../evidence/configuration/e03-outbound-nat.png), [E16](../evidence/configuration/e16-app-user-interface-assignment.png). Full assignment screenshot remains outstanding.

## N02 — ADMIN path

**Purpose:** Retain management after disabling VMware host/NAT bypass paths.

- On pfSense ADMIN, keep `ADMIN_PC` (192.168.210.1) as source for management. E06 had an incorrect SIEM source; E14 shows correction. Permit the existing management ports only (see policy matrix).
- On Windows physical host, retain VMnet11 address 192.168.210.1/24, no default gateway on that adapter. Add missing routes to 10.10.10/20/30/50.0/24 via 192.168.210.254; 10.10.40.0/24 already existed. Use [PowerShell example](../configs/admin-routes.ps1.example). Interface index 12 was observed, but recheck before reuse.
- Verify `route print -4`, a fresh pfSense WebGUI login, SSH to Wazuh and JumpServer, and dashboard/Indexer access when services are active.

**Expected:** Lab traffic uses ADMIN; ordinary host Internet remains on Wi-Fi. Capture the final route table and connection checks (missing).

## N03 — Wazuh

**Purpose:** Preserve Manager and Indexer IP while eliminating the old default route.

- Before: eth0 192.168.109.147/24 DHCP with default via 192.168.109.2, eth1 10.10.10.10/24 without default. E07/E08.
- Modify `/etc/systemd/network/10-soc-lab.network` to match the existing SOC NIC MAC, static IP `10.10.10.10/24`, gateway and DNS `10.10.10.254`; no DHCP. Example: [networkd file](../configs/wazuh/10-soc-lab.network.example).
- Reload and reconfigure the active SOC NIC. Verify routing before disabling NAT. Rename `20-eth0.network` to `.disabled`; power off and disconnect the NAT NIC, leaving the SOC NIC. Reboot and validate the route and DNS.

```bash
ip -br addr
ip route
ip route get 1.1.1.1
cat /etc/resolv.conf
getent hosts packages.wazuh.com
curl -4 -I --connect-timeout 10 https://packages.wazuh.com
```

**Observed:** User supplied single default route, pfSense DNS and HTTP/2 403 response from remote S3 endpoint. The HTTP response establishes reachability, not permission to download a package. TCP 9200 initially failed while Indexer was not running per operator; full application verification remains pending. Do not change certificates or re-enroll agents based solely on this migration.

## N04 — Ubuntu

**Purpose:** Move application services to APP_SERVER, retain data and SSH management.

- Prepare APP_SERVER rules and update `LINUX_ASSETS` to 10.10.30.20 at cutover. Preserve ADMIN/PAM SSH policies and Docker bridge networks.
- Baseline E09–E11: ens33 NAT; ens34 old LAN; ens38 disabled Suricata victim config; published/bound old-IP services. Stop and plan application-specific changes separately. Network migration may temporarily break these listeners.
- Disable the old Netplan files without deleting them. Disable cloud-init network generation. Create one file `01-network.yaml` with the existing ens34 and new static address, default gateway, DNS. See [Netplan example](../configs/ubuntu/01-network.yaml.example). Run `sudo netplan generate` and check merged `sudo netplan get`.
- Power off; disconnect ens33 and ens38, keep ens34 connected to VLAN30_APP_SERVER. Do not remove VMnet8 itself. Reboot.
- E15 recorded ARP `INCOMPLETE`; operator found the NIC was plugged into SOC by mistake. Correct VMware connection, not IP or firewall. E16 records the APP_SERVER/USER assignment. Validate ARP and re-test SSH/HTTPS.

```bash
ip -br addr
ip route
ip neigh show dev ens34
curl -4 -I --connect-timeout 10 https://archive.ubuntu.com
```

On Windows host: `Test-NetConnection 10.10.30.20 -Port 22`. Update the MobaXterm destination IP. User confirmed connectivity after correcting the VMnet; final screenshot was not supplied. E12 proves the new route and disabled old NICs, not the application state.

## N05 — Windows workstation

**Purpose:** Separate the Windows endpoint from server and SIEM zones.

Update `WINDOWS_ASSETS` to 10.10.50.30 at cutover. Configure the USER firewall. Connect only the intended NIC to VLAN50_USER, set IPv4 10.10.50.30/24, gateway and DNS 10.10.50.1 (standalone, not AD-domain configuration). Keep hostname and Wazuh identity. In E17 DNS resolved, but two old persistent routes via 10.10.10.254 remained. Remove only these exact obsolete routes if still present:

```powershell
Remove-NetRoute -DestinationPrefix '10.10.20.0/24' -NextHop '10.10.10.254' -PolicyStore PersistentStore -Confirm:$false
Remove-NetRoute -DestinationPrefix '10.10.40.0/24' -NextHop '10.10.10.254' -PolicyStore PersistentStore -Confirm:$false
route print -4
nslookup microsoft.com
Test-NetConnection www.microsoft.com -Port 443
Test-NetConnection 10.10.30.20 -Port 22
```

**Expected:** HTTPS True, direct USER→APP SSH False under final policy, Wazuh 1514 True if manager running. Final route cleanup and these TCP tests have no supplied evidence. Do not change Windows Defender Firewall or Sysmon merely to migrate subnets; verify relevant rule scopes separately.

## N06 — JumpServer

**Purpose:** Keep the existing PAM security boundary and authorization objects.

Keep VLAN40_PAM_MGMT, 10.10.40.10/24, default gateway and DNS 10.10.40.1. Check `ip -br addr`, `ip route` and `curl -4 -I --connect-timeout 10 https://github.com`. E18 shows the six existing PAM_MGMT rules. Verify final aliases and network state before updating the existing Linux and Windows Asset Address fields; do not recreate asset IDs. SSH, RDP, SFTP and audit regression remain pending.

## N07 — Kali

**Purpose:** Retain a controlled testing origin and eliminate auxiliary NAT.

Use eth1 / VLAN20_SEC_TEST, 10.10.20.40/24, gateway and DNS 10.10.20.1. E20 shows correct routing, eth0/eth2 down and a DNS error. Correct DNS in the active NetworkManager profile:

```bash
CON=$(nmcli -g GENERAL.CONNECTION device show eth1)
nmcli connection modify "$CON" ipv4.dns '10.10.20.1'
nmcli connection up "$CON"
getent ahostsv4 kali.org
curl -4 -I --connect-timeout 10 https://www.kali.org
```

If DNS is still unavailable, inspect pfSense DNS Resolver interface binding and ACL; do not enable broad firewall rules. User reported success after this step; final screenshot not supplied. E19 still has old destinations and broad test rules, so cleanup remains necessary.

## N08 onward — planned, not completed at the captured checkpoint

1. [Final firewall reconciliation](../policies/firewall-policy.md): rename LAN to SOC, move case rules to source zones, narrow test access, remove default allow and anti-lockout only after testing the ADMIN path and maintaining console recovery.
2. [Application and regression](../validation/README.md): update old bind addresses and validate agent flow, PAM access, detections and the existing AI pipeline without resetting databases.
3. [Centralized logging](centralized-logging.md): preserve old pfSense ingestion, verify transport and add PAM audit telemetry separately.

Every step should be tested with a new connection. Existing firewall states may outlive a rule change; clear only the affected test states when needed. Never publish credentials, keys, full appliance XML, or live evidence databases.
