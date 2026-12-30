# Screenshots & Diagrams

## Included Diagrams

- `topology.png` — Logical three-site network topology (`MCC`, `ANT`, `RES`) with VLANs, servers, and WAN links.
- `vlsm-allocation.png` — VLSM address block breakdown under `23.7.0.0/16`.
- `ospf-failover.png` — OSPF primary (metric `66`) vs. failover (metric `130`) path between `R-ANT` and the MCC servers.

## Verification Captures Checklist

Add Packet Tracer captures here as each verification step is completed:

- [ ] Full logical workspace with labels, notes, and host IPs visible (+ zoomed views per site)
- [ ] `show vlan brief` on all switches and `show interfaces trunk` on `CORE-MCC`
- [ ] `show ip interface brief` on `CORE-MCC` and routers (SVIs & subinterfaces)
- [ ] `show ip ospf neighbor` on `R-MCC` and `show ip route` on all three routers
- [ ] `SRV-DHCP` pool configuration and `ipconfig /all` outputs across VLANs
- [ ] `SRV-DNS` records and `nslookup` output
- [ ] `http://dash.lyra.local` in Web Browser (PC and `PHONE-VISITOR-1`)
- [ ] FTP `put` (`PC-ACU-1`) and `get` (`PC-SCIENCE-1`) with downloaded file open
- [ ] Email send/receive between `flightdir@lyra.local` and `acu1@lyra.local`
- [ ] `AP-VISITOR` and `AP-FIELD` WPA2-PSK settings + wireless client DHCP lease
- [ ] SSH allowed from `PC-IT-ADMIN` (VLAN 50) and refused from `PC-FLIGHT-DIR` (VLAN 10)
- [ ] `VISITOR-WIFI` ACL ping test and `show access-lists` hit counts on `CORE-MCC`
- [ ] Port-security status and err-disabled violation test
- [ ] OSPF failover: `tracert` and `show ip route 23.7.2.128` before and after link shutdown
- [ ] `SRV-DHCP` Syslog entries and `show ntp status` / `show clock`
- [ ] *(Optional add-ons)* `show ip nat translations`, RADIUS login, DHCP snooping
