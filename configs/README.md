# Configuration examples

These are **documentation templates**, not exported live configuration files. Use console access; review NIC names, MAC and existing routes before applying. No secret material is included. Do not copy into a live host unchanged without verification. These files deliberately end in `.example`.

- `admin-routes.ps1.example`: adds the four routes missing in the provided baseline. The PAM route already existed.
- `wazuh/10-soc-lab.network.example`: intended systemd-networkd configuration. Replace the placeholder MAC with the actual SOC adapter MAC before use.
- `ubuntu/01-network.yaml.example`: reproduces the observed simplified static configuration. Existing Netplan files were disabled, not merged.
- `windows-and-kali.md`: static addresses and verification commands.
