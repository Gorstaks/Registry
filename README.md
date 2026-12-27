# Windows registry packs

These files change Windows security, networking, services and desktop behavior. Pick the setting you need and inspect that file. Importing the whole collection can disable services, restrict script execution or interrupt network access.

Save the affected keys and make a recovery plan first. Merging a registry file writes values immediately. Deleting the downloaded file afterward does not undo them. Machine-wide keys usually require administrator rights.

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

## Legal disclaimer

Importing a registry file can overwrite settings immediately and may prevent applications or Windows from starting. Inspect the changes and back up the affected keys and system first.

This project is provided as is. To the extent permitted by law, the authors and contributors disclaim warranties and liability for harm arising from its use. This notice does not change any applicable license or limit rights that the law protects.
