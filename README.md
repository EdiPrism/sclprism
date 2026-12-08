# SclPrism IEC 61850 Viewer — Offline Power-Grid SCL (`.scd`/`.icd`/`.cid`), GOOSE/SV PCAP & NERC-CIP Workbench for JetBrains IDEs

[![JetBrains Marketplace](https://img.shields.io/badge/JetBrains_Marketplace-SclPrism_%2337169-087CFA)](https://plugins.jetbrains.com/plugin/37169-sclprism-iec-61850-viewer)
[![Portal](https://img.shields.io/badge/Docs_%26_Reference-ediprism.github.io%2Fscl%2F-1D4ED8)](https://ediprism.github.io/scl/)
[![Execution](https://img.shields.io/badge/Execution-100%25_Offline_%26_Air--Gapped-10B981)](https://ediprism.github.io/privacy.html)
[![Platform](https://img.shields.io/badge/JetBrains_IDEs-2025.1%2B_(IDEA_%2F_CLion_%2F_PyCharm_%2F_Rider)-087CFA)](https://plugins.jetbrains.com/plugin/37169-sclprism-iec-61850-viewer)

**Deterministic, 100% offline / air-gapped power-grid substation automation workbench for `IEC 61850-6 SCL` files (`.scd`, `.icd`, `.cid`, `.ssd`, `.iid`, `.sed`) and Layer-2 `GOOSE (0x88B8)` / `Sampled Values (0x88BA)` packet captures featuring Substation/IED/LogicalNode inspection, IP/MAC/APPID/VLAN communication matrices, offline collision validation, pure-JVM ASN.1 BER GOOSE PCAP decoding, semantic `Ctrl+D` substation diff, and deterministic `HmacSHA256` NERC-CIP anonymization across all JetBrains IDEs.**

![SclPrism Live IDE Walkthrough](./assets/sclprism-showcase.gif)

---

## Live JetBrains IDE Captures

| Feature | Live Capture |
| :--- | :--- |
| **IEC 61850-6 Substation, IED & Logical Node Explorer** | ![Substation & IEDs](./assets/01-iec61850-substation-ieds-and-logical-nodes.png) |
| **Offline IPv4 / MAC / `APPID` Collision & `ExtRef` Validator** | ![SCL Collision Validator](./assets/02-scl-ip-mac-appid-collision-validator.png) |
| **Pure-JVM `GOOSE (0x88B8)` & `SV (0x88BA)` PCAP Decoder** | ![GOOSE/SV PCAP Decoder](./assets/03-pure-jvm-goose-sv-pcap-decoder.png) |
| **Semantic Substation Revision Diff (`Ctrl+D`)** | ![Semantic SCL Diff](./assets/04-semantic-substation-diff-ctrl-d.png) |
| **Substation Comm Matrix CSV / JSON Export** | ![Comm Matrix Export](./assets/05-substation-comm-matrix-csv-json-export.png) |
| **Deterministic `HmacSHA256` NERC-CIP Anonymizer (`Alt+Shift+R`)** | ![NERC-CIP Anonymizer](./assets/06-nerc-cip-substation-anonymizer.png) |

---

## Free Tier vs. `[Pro]` Feature Matrix

| Capability | Free Tier | `[Pro]` Tier (14-Day Free Trial) |
| :--- | :---: | :---: |
| **Dedicated `.scd` / `.icd` / `.cid` / `.ssd` / `.iid` / `.sed` Inspector & XML Syntax Highlighting** | Yes | Yes |
| **Substation Communication Matrix (`ConnectedAP` IPv4, GOOSE & SV MAC, `APPID`, `VLAN-ID`, Priority) + IED Logical Nodes** | Yes | Yes |
| **Click-to-Line Editor Navigation & Zero Startup Nag Modals** | Yes | Yes |
| **Offline Duplicate IPv4 / Multicast MAC / `APPID` / VLAN-ID Collision, Dangling `DataSet` & Orphan `ExtRef` Validator** | — | **Yes** |
| **Pure-JVM Offline `GOOSE (0x88B8)` & `SV (0x88BA)` `.pcap`/`.pcapng` & ASN.1 BER Hex Decoder (Zero `libpcap`)** | — | **Yes** |
| **Semantic `.scd` / `.cid` Substation Revision Diff (`Alt+Shift+B` & Native `Ctrl+D`)** | — | **Yes** |
| **Deterministic `HmacSHA256` NERC-CIP Anonymizer (`Alt+Shift+R`) Remapping Production IPs to RFC 5737 (`198.51.100.x`) + CSV/JSON Export** | — | **Yes** |

---

## Legal, Privacy & Support

- **Privacy & Air-Gapped Security Attestation:** [PRIVACY.md](./PRIVACY.md) • [ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)
- **End-User License Agreement (EULA):** [EULA.md](./EULA.md) • [ediprism.github.io/eula.html](https://ediprism.github.io/eula.html)
- **Release Notes:** [CHANGELOG.md](./CHANGELOG.md)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/EdiPrism/sclprism/issues)

*IEC 61850 is an international standard of the International Electrotechnical Commission (IEC). NERC CIP is a reliability standard of the North American Electric Reliability Corporation. SclPrism is an independent clean-room developer tool by EdiPrism and is not affiliated with, endorsed by, or sponsored by IEC, NERC, UCA International Users Group, or JetBrains s.r.o.*
