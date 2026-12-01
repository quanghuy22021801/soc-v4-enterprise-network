# N11 — Centralized logging and PAM–SIEM integration (planned)

## Objective

Add security visibility for privileged access while maintaining previous pfSense and endpoint telemetry. The existing V2/V3 repository already describes pfSense filterlog reception; verify that pipeline instead of building a duplicate receiver. The current V4 checkpoint does not contain new raw log samples, decoders, detection rules, or live PAM alerts.

```mermaid
flowchart LR
  F[pfSense firewall logs] --> R[Existing or verified receiver]
  P[JumpServer audit events] --> R
  L[Ubuntu Wazuh Agent] --> W[Wazuh Manager]
  E[Windows Wazuh Agent] --> W
  R --> W
  W --> I[Indexer and Dashboard]
  I --> A[Existing AI-SOC pipeline]
```

## Implementation sequence

1. Inventory current syslog receiver, ports, transport, certificates and Wazuh inputs without changing old settings. Confirm the installed JumpServer CE exposes an audit-export/log-forwarding mechanism and actual event categories. Check supported transport and whether a restart is required; avoid interrupting live PAM sessions.
2. For pfSense-originated logs use the existing supported source interface and receiver. Locally generated firewall logs may follow different routing/filter behavior from forwarded interface traffic. For JumpServer-originated log flows, allow only `PAM_SERVER → SIEM_SERVER` on the chosen protocol/port on PAM_MGMT. Do not assume TCP or UDP 514 until confirmed; use authenticated/encrypted transport when available or a controlled relay if appropriate.
3. Collect a small real raw-event sample per supported category. Protect credentials, command output and potentially sensitive identifiers; do not forward session videos, keys or passwords. Establish retention and access controls. Avoid enabling unlimited archives or exposing the receiver to all networks.
4. Parse actual event fields, then create a separate rule group, e.g. `jumpserver_pam`, using free custom IDs after checking conflicts with V1–V3. Use `wazuh-logtest` and actual raw samples before live tests. Do not invent a log schema from a UI table.
5. Perform approved positive and negative controls. Confirm a genuine live Wazuh alert in the correct time window, and verify existing detections still work. Only then add optional PAM filters to the existing AI collector.

| Candidate event | Why collect | Detection expectation |
|---|---|---|
| Login success and failure | Account/source/time audit trail | Baseline; alert on ACL rejection or meaningful repeated failures |
| Session commands | Administrative activity | Alert on forbidden command if rejection field is present |
| SSH/RDP session metadata | Traceability | Audit; not every normal session is an incident |
| File transfer metadata | Data movement | Alert on denied transfer only if failure is actually exported |
| Authorization/operation changes | Privileged policy changes | Review unexpected changes; routine approved changes are informational |

These are desired event categories, not guaranteed export fields of the installed CE. Keep source event, normalized record and alert distinct. Do not claim an integration was implemented until fresh source-to-SIEM evidence exists.

## Acceptance criteria

- A new firewall event from the V4 topology reaches Wazuh with correct time and original network IPs.
- A new JumpServer event is captured at the receiver and decoded; positive/negative tests distinguish normal and denied actions.
- Existing Wazuh agents and V3 pipeline remain healthy.
- Evidence includes sender/receiver configuration (sanitized), raw sample, matched rule, and dashboard/live alert. None are included as completed in this checkpoint.
