# Changelog — SclPrism IEC 61850 Viewer

## [1.0.0] — 2026-12-07
- **Initial Release (`PSCLPRISM`):**
  - 100% offline `IEC 61850-6 SCL` (`.scd`, `.icd`, `.cid`, `.ssd`, `.iid`, `.sed`) parser and syntax highlighter with Substation Communication Matrix (`ConnectedAP` IPv4, GOOSE & SV MAC, `APPID`, `VLAN-ID`, Priority) and IED Logical Node (`XCBR`, `MMXU`, `PTOC`, `PDIF`, `RBRF`, etc.) explorer.
  - `[Pro]` Offline collision validator detecting duplicate IPv4s, duplicate GOOSE/SV multicast MACs, duplicate `APPID`s, invalid multicast prefixes/VLANs, dangling `DataSet` control block references, and orphan `ExtRef` subscriptions.
  - `[Pro]` Pure-JVM offline IEEE 802.1Q + ASN.1 BER `GOOSE (0x88B8)` & `SV (0x88BA)` `.pcap`/`.pcapng` and hex frame decoder cross-matched against the active `.scd`.
  - `[Pro]` Semantic `.scd`/`.cid` substation revision diff (`Alt+Shift+B` & `Ctrl+D`), CSV/JSON matrix export, and deterministic `HmacSHA256` NERC-CIP anonymizer (`Alt+Shift+R`) remapping IPs into RFC 5737 (`198.51.100.x`) while preserving internal `ConnectedAP`/`ExtRef` links.
