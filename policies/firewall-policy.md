# Firewall policy and reconciliation

The rule matrix separates screenshot-observed configuration from target policy and test-only flows. It is a review artifact, not an importable pfSense configuration. `Pass` rules are stateful and placed on the originating zone. Return traffic does not need a duplicate rule. Specific blocks precede overlapping passes. All examples use IPv4; review IPv6 separately, including automatic or legacy rules.

## Aliases

| Alias | V4 target | Notes |
|---|---|---|
| ADMIN_PC | 192.168.210.1 | Existing; do not create a duplicate ADMIN_HOST |
| SIEM_SERVER | 10.10.10.10 | Retained |
| PAM_SERVER | 10.10.40.10 | Retained |
| SEC_TEST_HOST | 10.10.20.40 | Retained |
| LINUX_ASSETS | 10.10.30.20 | Update from 10.10.10.20; recapture |
| WINDOWS_ASSETS | 10.10.50.30 | Update from 10.10.10.30; recapture |
| PAM_TEST_CLIENTS | 10.10.50.30 if retained for a new controlled test | Old address shown in E04; not a permanent exception |
| PRIVATE_NETS | 10.0.0.0/8; 172.16.0.0/12; 192.168.0.0/16 | RFC1918 only; invert destination for restricted web egress |
| SIEM_ADMIN_PORTS | 22, 443, 9200 | Add 55000 only if a verified client needs Manager API |
| WEB_PORTS | 80, 443 | TCP |

E04 is the before-migration alias screenshot. E05 establishes port aliases. A final alias screenshot is required. `!PRIVATE_NETS` means not in that alias; it is not proof a destination is public Internet (other special-use ranges exist). Use approved egress destinations or an egress proxy in production where appropriate.

## Rule groups and least privilege

| Interface | Core flows | State at checkpoint |
|---|---|---|
| ADMIN | pfSense GUI, SIEM management, PAM HTTPS/SSH, Linux maintenance | Observed E14; duplicate GUI rule and optional SSH need review |
| APP_SERVER | DNS, NTP, agent 1514, web updates | Observed E13 |
| USER | DNS, NTP, agent 1514, web egress | Guided, not captured |
| PAM_MGMT | Linux SSH/SFTP, Windows RDP/SSH, DNS, NTP, updates | Observed E18; NTP currently unrestricted destination |
| SEC_TEST | DNS, NTP, updates, explicit PAM block; scoped tests | Observed E19; stale destinations and broad passes remain |
| SOC | DNS, NTP, web updates; inbound from other zones via their source rules | Planned; old LAN allow-any cleanup not captured |
| WAN | Existing NAT; no new public inbound service | Target; full WAN rules not captured |

DNS and NTP rules to the gateway assume services listen on the source interface. The screenshot shows PAM UDP/123 to any destination; narrow to approved NTP sources only after verifying synchronization. For Wazuh 1514, preserve the actual transport of the existing agents. 1515 enrollment is an on-demand exception, not a permanent requirement for connected agents. No inter-zone NAT is intended.

## N08 cleanup checklist

1. Verify a new ADMIN WebGUI login and console recovery. Confirm all five host routes and SIEM access before removing legacy access.
2. Rename LAN Description to SOC, retain existing internal interface identity, port, and `10.10.10.254`. OPT1 was already shown as SEC_TEST.
3. Build SOC DNS/NTP/update rules. Review any existing pfSense syslog receiver, agent traffic and AI collector dependencies before disabling old defaults. If existing services require other flows, add exact source/destination/ports rather than allow-any.
4. Copy the old Windows-to-Kali CASE02 containment/allow rules to USER. Replace IPs with `WINDOWS_ASSETS` and `SEC_TEST_HOST`. Port 8080 is the documented lab transfer endpoint. Preserve block-before-pass and test only the intended policy state; do not keep a broad TCP pass.
5. In SEC_TEST, replace old destination IPs with current asset aliases only for rules that are still needed. Scope CASE01 to SSH TCP/22 (the captured rule is TCP any). Preserve CASE02 RDP block before allow; enable a narrow allow only during authorized test and restore containment afterward. CASE03 uses TCP/8088, CASE04 uses TCP/61626, and CASE05 baseline uses TCP/8081 only if the service is enabled for testing. Disable stale rules, do not silently delete historical evidence.
6. Disable duplicate EasyRule/temporary HTTP and old default LAN IPv4/IPv6 allows only after fresh tests. Verify no floating/interface-group rules undermine the intended policy. Consider disabling anti-lockout from SOC only after verifying independent ADMIN access and console recovery.
7. Retain default deny and enable useful deny logging; avoid collecting excessive routine traffic without retention controls. Review matching rule IDs/states. Existing established states can persist across policy changes; clear only affected test flows before negative tests.
8. Verify direct USER-to-APP SSH blocked while PAM-to-APP SSH and intended service connectivity succeed. Document the deliberate direct ADMIN maintenance exception and remaining same-segment/host access limitations.

## Controlled testing

Case rules are isolated lab exceptions. Never apply intentionally permissive test access to an uncontrolled production network. Retain old evidence with original source/destination IPs and capture new V4 events with new addresses, timestamps and rule labels.

See [firewall-matrix.csv](firewall-matrix.csv) for the per-flow register, including observed vs planned rules. The final effective policy requires inspection of all applicable rules, aliases, states, host firewalls and active services.
