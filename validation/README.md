# Dependency reconciliation and regression plan

The network migration preserves historical records; it does not certify V3 applications after readdressing. The archived V1–V3 audited repository dated 21 November 2026 was used as a cross-reference for case labels, rule IDs and original collector/tunnel design. The live configuration was not available for inspection.

## N09 — Update only verified dependencies

| Component | Required review | Do not do |
|---|---|---|
| Wazuh Manager / Indexer | Service status, bind address, API access, host firewall and TLS trust; validate 1514 agents | Reinstall, reset index or regenerate certs simply because endpoint IPs changed |
| Ubuntu agent | Manager address, registered IP restriction, localfile paths | Delete/re-enroll existing agent unnecessarily |
| Windows agent | Manager address, connection, Sysmon and event channels | Reinstall Sysmon or reset Agent ID |
| JumpServer | Update existing Linux/Windows Asset Address; test existing SSH, RDP and SFTP | Delete/recreate assets or modify credentials unnecessarily |
| Apache CASE05 | Old bind 10.10.10.20:8081; inspect Compose or original run settings | Blind `docker rm`, delete volumes or claim 100524 live alert |
| Next.js / other listeners | Inspect sockets 8088, 18080 and active service configs | Change app version as part of network migration |
| ActiveMQ CASE04 | Inspect relay/bind 61626 and container state; preserve internal bridges | Recreate containers without inspecting data and config |
| FreeRADIUS | Update references to server old IP and permitted client/NAS addresses where applicable; verify TLS identity | Regenerate CA/private keys unnecessarily |
| Suricata | Old dedicated NIC is down; review new capture interface and visibility | Claim old sensor topology still active |
| M1–M4 / Groq / Workbench | Inspect actual `.env` privately, SSH tunnel destination, API endpoint, profiles, filters, checkpoint and test fresh events | Replace database or hardcode guessed API paths |

Before changes, inventory listener binds and Docker port mappings on Ubuntu. Preserve each stopped container and existing volume, inspect actual configuration, update the supported Compose/run definition and recreate only when necessary. Container published-port settings generally cannot be edited in place; preserve all existing deployment options. Do not expose intentionally vulnerable services to WAN or unrelated zones. The existing screenshot reveals listeners on 8088/8081/18080; exact process ownership beyond the Apache container is still unverified. The CASE04 bridge mapping is historical, not proof the current stopped container still has the same address.

Example read-only inventory:

```bash
sudo ss -lntup
sudo docker ps -a --format 'table {{.Names}}	{{.Status}}	{{.Ports}}'
sudo docker inspect $(sudo docker ps -aq) --format '{{.Name}} {{json .HostConfig.PortBindings}}'
```

## N10 — Test from the network outward

1. Verify interface state, gateway, DNS, HTTPS, ADMIN management and the final aliases.
2. Start existing Wazuh services if needed; verify Manager, Indexer, Dashboard and both endpoint agent identities. A TCP handshake is not equivalent to log ingestion.
3. Validate PAM login, SSH/RDP/SFTP and audit with the new Asset addresses. Confirm no unintended privilege expansion.
4. Replay only authorized, scoped validation procedures from existing case reports. Check actual flow, log, rule ID and timestamps. Preserve historical V1–V3 artifacts unchanged.
5. Run the existing M1 collector health/doctor procedure against the configured endpoint (the historical collector used a restricted SSH/HTTPS tunnel). Verify TLS rather than permanently using `-k`. Check fresh indexed alert, dedup/checkpoint, M2/M4 investigation records, AI assessment and analyst review. Do not assume direct 9200 access is required if tunnel design still applies.
6. Re-test negative network policies and restore test-only firewall exceptions to intended containment.

## Prior case dependencies (not V4 PASS)

| Case | Historic detection IDs / network dependency | V4 verification |
|---|---|---|
| CASE01 | 111020/111021, cross-zone SSH | Linux SSH path and new-source events |
| CASE02 | 100311/100313; RDP and outbound HTTP 8080 | USER rule relocation; behavioral alert and containment |
| CASE03 | 100410/100411/100412; web 8088 | New application binding and telemetry |
| CASE04 | 100422 and related case rules; historical relay 61626 | Application/bridge connectivity, multi-source correlation and AI |
| CASE05 | 100524 baseline only; Apache 8081 | HTTP baseline then verify real log ingestion and rule firing; prior live detection not established |

The archived V3 repo documented M4 multi-source correlation in addition to M1, M2 and M3. Preserve the actual installed modules and profile settings. The historical AI assessment and source case status do not become V4 live validation merely by retaining them.

Use [regression-matrix.csv](regression-matrix.csv) to record actual status with fresh evidence. Do not mark Pending tests as PASS without observation. Synchronize time sources and compare UTC/local timestamps before incident correlation. Suricata legacy network disconnection may require a separate visibility design; do not confuse offline PCAP analysis with live IDS coverage.
