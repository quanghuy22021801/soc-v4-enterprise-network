# User-supplied terminal observations

The excerpts below were pasted as text in the migration conversation on 30 November 2026. They are not newly generated commands, screenshots or raw packet capture files. Only relevant lines are reproduced. No timestamps or alert IDs are inferred.

## ADMIN routing before adding four missing routes

```text
Interface List
12 ... VMware Virtual Ethernet Adapter for VMnet11
Active Routes:
0.0.0.0       0.0.0.0       192.168.10.1    192.168.10.51    30
10.10.40.0    255.255.255.0 192.168.210.254 192.168.210.1     36
Persistent Routes:
10.10.40.0    255.255.255.0 192.168.210.254 1
```

The existing PAM route was observed. Four additional routes were instructed; their final persistent table was not supplied.

## Wazuh after removing the auxiliary NAT path

```text
ault via 10.10.10.254 dev eth1 proto static
10.10.10.0/24 dev eth1 proto kernel scope link src 10.10.10.10
1.1.1.1 via 10.10.10.254 dev eth1 src 10.10.10.10 uid 1000
    cache
nameserver 10.10.10.254
search .
HTTP/2 403
content-type: application/xml
x-amz-bucket-region: us-west-1
server: AmazonS3
```

The first pasted line is truncated in the original. The route lookup, DNS output and remote HTTPS response support network reachability. HTTP 403 is not successful resource authorization. An earlier 9200 failure was explained by the user as the service not running. Indexer/Collector application checks remain pending.

## User-reported outcomes (not screenshot-backed)

- Ubuntu: the operator found ens34 attached to the SOC VMnet by mistake, corrected it to APP_SERVER, then confirmed completion of the suggested gateway/Internet/SSH checks.
- Windows: the operator reported completion of the network stage; the supplied screenshot still shows obsolete persistent routes. Final deletion and TCP tests were not supplied.
- Kali: after DNS correction guidance, the operator said `ok done`. The available screenshot shows the earlier failure, not the successful retest.
- pfSense: seven interface setup was confirmed in chat; only a partial APP_SERVER/USER assignment image is available.
- JumpServer: PAM_MGMT rules were provided; no final guest route or successful new-IP asset session was supplied.

No additional verification claims are made from these acknowledgments.
