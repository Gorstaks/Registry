# Registry

Windows registry packs for security, privacy, performance, networking, and shell UX.

**Author:** Gorstak  
**Import:** right-click -> *Merge*, or `reg import <file.reg>` (elevated for HKLM)

> Review before applying. Many keys harden or lock down the system.  
> Large dumps (`Immunity`, `IPSec`, `Firewall`) can take time to import.

---

## Layout

| File | Purpose |
|------|---------|
| **HKLM.reg** | Machine baseline: policies, LSA/SAM, ASR rules, TLS, SMB, Defender, privacy, shell entries (916 values). Includes WinINet server certificate revocation policy. |
| **HKCU.reg** | Per-user baseline: Explorer, privacy, clipboard, GameDVR, browser user policies (404 values) |
| **Restrictions.reg** | Script lockdown generated from ScriptKiddieShield. Applies to administrators too and blocks listed script types under Windows and Program Files. This may interrupt installers and maintenance. The runtime shield is needed for interpreter arguments; registry rules alone cannot cover all execution. The viewer requires the installed shield. |
| **Performance.reg** | Desktop snappiness, explorer UX, Game Mode, GPU/app power profiles |
| **Network.reg** | SCHANNEL/cipher hardening, DNS-over-HTTPS (DoH) policy |
| **Browsers.reg** | Chrome / Edge / Brave / Firefox / Arc enterprise policies |
| **UI.reg** | Shell cosmetics, context menus, desktop presentation |
| **Services.reg** | Start types for 94 services; remote-access services disabled, matching Gnyida |
| **Cleanup.reg** | Remove noisy app-event schemes and leftover shell classes |
| **Firewall.reg** | Windows Firewall policy + Base Filtering Engine (BFE) dump |
| **IPSec.reg** | IPSec filters and local policy objects |
| **GeoBlock-PAC.reg** | Optional PAC for geo restriction bypass |
| **Immunity.reg** | Bulk Zone.Identifier / MOTW immunity entries (very large) |

---

## Suggested apply order

1. `HKLM.reg` -> `HKCU.reg` -> `Restrictions.reg`
2. `Network.reg` -> `Firewall.reg` -> `IPSec.reg` (optional)
3. `Browsers.reg`
4. `Performance.reg` -> `UI.reg` -> `Services.reg` -> `Cleanup.reg`
5. Optional: `GeoBlock-PAC.reg`, `Immunity.reg`

### Conflicts to note

- **GeoBlock-PAC.reg** sets `AutoConfigURL`; do not combine it with another PAC file.
- **HKLM.reg** and **HKCU.reg** are the same files GSecurity ships. If the Policies GPO is installed, Group Policy enforces the same values anyway.

---

## What was merged

| Category file | Former files |
|---------------|--------------|
| HKLM / HKCU | `Policies`, `Security`, `Privacy`, `GSecurity`, the Policies GPO, and the earlier full hive exports (`HKLM`, `HKCU`, `HKU`) |
| Performance | `Perf`, `Games` |
| Network | `Network`, `DoT` |
| Browsers | `Browsers`, `Brave` |
| UI | `Sminkica` |
| Services | `Services` |
| Cleanup | `JetCleanup` |
| Firewall | `Firewall`, `BFE` |
| IPSec | `IPSec`, `IPSecPolicy` |
| GeoBlock-PAC | `GeoBlockBypass` |
| Immunity | *(unchanged)* |

Removed in this revision: `Certificates`, `GodsProtection`, `Merged`, `Policies`, `Privacy`, `Security`, `GSecurity`, `HKU`, `SimpleSystemTweaker`, `UWT`, `W10Privacy`, `WinaeroTweaker`, `Windows 10 Recommended Enhanced`, `WiseGameBooster`. They remain in the repository history.
