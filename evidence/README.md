# Evidence gallery and provenance

**20 actual screenshots** from the 30 November 2026 network migration. The files are byte-identical to the supplied captures. Configuration, baseline and troubleshooting evidence are separated. No fabricated screenshots. SHA-256 and source filename mapping are in [index.csv](index.csv). Text-only results are in [observations.md](observations.md).

| Evidence | Category | Interpretation |
|---|---|---|
| [E01](debug/e01-vmnet-rename-mismatch.png) | debug | Initial SEC_TEST label on wrong 192.168.10.0/24 network; corrected in E02. |
| [E02](configuration/e02-vmnet-final.png) | configuration | Six named internal networks; only ADMIN host-connected in visible project rows; WAN DHCP retained. |
| [E03](configuration/e03-outbound-nat.png) | configuration | Automatic WAN outbound NAT includes all six lab subnets; not a connectivity test. |
| [E04](configuration/e04-ip-alias-baseline.png) | configuration | Existing aliases before Ubuntu/Windows IP change; old asset addresses are intentional baseline. |
| [E05](configuration/e05-port-aliases.png) | configuration | SIEM_ADMIN_PORTS 22/443/9200; WEB_PORTS 80/443. |
| [E06](debug/e06-admin-rule-source-error.png) | debug | SIEM management rule initially had SIEM_SERVER as source; corrected in E14. |
| [E07](baseline/e07-wazuh-routing-before.png) | baseline | Wazuh previously used eth0 VMware NAT default route; eth1 retained SIEM address. |
| [E08](baseline/e08-wazuh-networkd-before.png) | baseline | networkd files show static SOC address without default gateway and generic Ethernet DHCP. |
| [E09](baseline/e09-ubuntu-network-before.png) | baseline | Ubuntu had NAT, original LAN, inactive third NIC and Docker bridges. |
| [E10](baseline/e10-ubuntu-netplan-services-before.png) | baseline | Merged Netplan and sockets reveal old IP bindings at 8088, 8081, 18080; RADIUS listens on UDP 1812/1813. |
| [E11](baseline/e11-ubuntu-docker-before.png) | baseline | Apache active on old IP:8081; ActiveMQ/Next.js containers exited; no application regression claim. |
| [E12](configuration/e12-ubuntu-routing-after.png) | configuration | ens34 10.10.30.20/24; default via 10.10.30.1; other physical NICs DOWN; bridges retained. |
| [E13](configuration/e13-app-server-rules.png) | configuration | APP_SERVER DNS/NTP, agent 1514 and web egress rules; no broad allow in shown list. |
| [E14](configuration/e14-admin-rules-corrected.png) | configuration | SIEM source corrected to ADMIN_PC; Linux SSH, PAM HTTPS/SSH and pfSense administration rules visible. |
| [E15](debug/e15-ubuntu-arp-failure.png) | debug | Correct Netplan but gateway ARP INCOMPLETE; host unreachable. User later confirmed wrong VMnet and corrected it. |
| [E16](configuration/e16-app-user-interface-assignment.png) | configuration | APP_SERVER mapped to em5 and USER to em6; partial assignment view, not proof of all interfaces. |
| [E17](configuration/e17-windows-routing-dns.png) | configuration | Windows new default gateway and successful DNS; old persistent routes still present in capture. |
| [E18](configuration/e18-pam-mgmt-rules.png) | configuration | Six PAM rules including SSH/RDP, DNS/NTP, web egress; no live Asset connection shown. |
| [E19](configuration/e19-sec-test-rules-before-cleanup.png) | configuration | Kali source rules and old case destinations; broad TCP allow and containment rule remain to reconcile. |
| [E20](debug/e20-kali-routing-dns-failure.png) | debug | Correct single active NIC and route; DNS failure at capture. Later user confirmed fix, no final screenshot. |

## Final evidence still needed

Capture the following on the live lab; these are **not** included as completed evidence.

| Suggested name | Required content |
|---|---|
| V4_E21_pfSense_Final_Interfaces.png | All seven interfaces and gateway IPs |
| V4_E22_ADMIN_Persistent_Routes.png | Final five host routes and ADMIN access |
| V4_E23_Wazuh_Final_Network.png | Single SOC route, DNS and HTTPS |
| V4_E24_Ubuntu_SSH_HTTPS.png | New-IP MobaXterm session and HTTPS after VMnet fix |
| V4_E25_USER_Rules_Routes.png | Final USER rules and cleaned route table (use separate images if necessary) |
| V4_E26_JumpServer_Final_Network.png | Guest network output; subsequent SSH/RDP evidence separate |
| V4_E27_Kali_DNS_HTTPS.png | Successful DNS and HTTPS retest |
| V4_E28_Final_Aliases.png | Updated Linux and Windows asset aliases |
| V4_E29_SOC_SEC_TEST_USER_Final_Policies.png | Final rule sets, default deny and disabled stale rules (separate images) |
| V4_E30_Regression_and_Logging/ | New agent, application, V3 pipeline, PAM and SIEM evidence as per test matrix |

The included screenshots show private lab IPs, virtual NIC MACs, and local account/hostname identifiers. No obvious passwords, API keys or tokens are visible in the reviewed images. They are unchanged for provenance; decide whether to redact local identifiers before publishing to a public repository. Do not add raw configs with credentials, private keys, or real event databases.
