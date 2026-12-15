# Projektstatus – FISI Homelab

**Hardware-Basis:** Lenovo ThinkPad T15 Gen 2 (Windows 11 Pro)  
**Ziel:** Aufbau einer praxisnahen IT-Infrastruktur als Freizeit-Übung für die Systemintegration.

## Fortschrittsübersicht

| Woche | Modul | Thema | Status | Dokumentation |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 01-Netzwerk-OPNsense | Firewall, Routing & Netzsegmentierung | 🟡 In Arbeit | [Zum Ordner](./01-Netzwerk-OPNsense) |
| 2 | 02-Linux-Server | Ubuntu Server & SSH-Absicherung | ⬜ Geplant | [Zum Ordner](./02-Linux-Server) |
| 3 | 03-Docker-Monitoring | Container-Dienste & Monitoring | ⬜ Geplant | [Zum Ordner](./03-Docker-Monitoring) |
| 4 | 04-Windows-Server-AD | Active Directory, DNS & DHCP | ⬜ Geplant | [Zum Ordner](./04-Windows-Server-AD) |
| 5 | 05-Backup-Restore | Backup-Konzept & Wiederherstellungstest | ⬜ Geplant | [Zum Ordner](./05-Backup-Restore) |
| 6 | 06-VPN-Automatisierung | WireGuard VPN & Ansible | ⬜ Geplant | [Zum Ordner](./06-VPN-Automatisierung) |

## Aktuelle Meilensteine & Logbuch
- **[15.12.2026]:** GitHub-Repository und Projektstruktur aufgesetzt.
- **15.12.2026:** Erster Test-Eintrag.
- **15.12.2026:** Lokale Ordnerstruktur unter `C:\Homelab` (`GitHub\fisi-homelab`, `VMs`, `ISOs`) ohne OneDrive-Abhängigkeit aufgebaut und Git-Sync (VS Code -> GitHub) verifiziert.
- **15.12.2026:** VMware Workstation Pro (Version 26H1u1) installiert, Standard-Speicherort für VMs auf `C:\Homelab\VMs` gesetzt und Windows Hypervisor Platform als Unterbau beibehalten.
- **Nächster Schritt:** Start von Modul 01 (`01-Netzwerk-OPNsense`) – OPNsense-ISO herunterladen, VM anlegen und WAN/LAN-Netzwerke einrichten.
