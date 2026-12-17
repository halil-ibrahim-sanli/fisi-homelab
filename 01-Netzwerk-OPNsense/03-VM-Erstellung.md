# OPNsense – Erstellung der virtuellen Maschine

## 1. Ziel

Erstellung einer virtuellen Maschine in VMware Workstation Pro als Grundlage für die OPNsense-Firewall.

## 2. Allgemeine VM-Einstellungen

| Eigenschaft | Konfiguration |
|---|---|
| Name | OPNsense-Firewall |
| Speicherort | `C:\Homelab\VMs\OPNsense-Firewall` |
| Virtualisierungssoftware | VMware Workstation Pro 26H1u1 |
| Gastbetriebssystem | FreeBSD-kompatibles System |
| Firmware | UEFI |
| Secure Boot | Deaktiviert |

## 3. Hardwarekonfiguration

| Komponente | Einstellung |
|---|---|
| Prozessoren | 1 |
| Kerne pro Prozessor | 2 |
| Virtuelle CPUs insgesamt | 2 |
| Arbeitsspeicher | 4096 MB |
| Festplatte | 20 GB |
| Festplattentyp | SCSI |
| SCSI-Controller | LSI Logic SAS |
| CD/DVD-Laufwerk | IDE |

Die virtuelle Festplatte wird dynamisch belegt. Der angezeigte Speicherbedarf auf dem Host kann deshalb zunächst deutlich kleiner als die konfigurierte maximale Größe sein.

## 4. Netzwerkschnittstellen

Die virtuelle Maschine besitzt zwei Netzwerkschnittstellen:

| Adapter | VMware-Netzwerk | Geplante Funktion |
|---|---|---|
| Netzwerkadapter 1 | NAT (VMnet8) | WAN |
| Netzwerkadapter 2 | Custom (VMnet2) | LAN |

Für beide Netzwerkadapter ist vorgesehen, dass sie beim Einschalten der VM verbunden werden.

## 5. Installationsmedium

Als Installationsmedium wurde folgende ISO-Datei verwendet:

`OPNsense-26.7-dvd-amd64.iso`

Die ISO-Datei wurde über das virtuelle CD/DVD-Laufwerk eingebunden.

Nach der Installation wurde die Verbindung zur ISO-Datei getrennt, damit die VM anschließend von der virtuellen Festplatte starten kann.

## 6. Virtuelle Festplatte

Die virtuelle Festplattendatei befindet sich unter:

`C:\Homelab\VMs\OPNsense-Firewall\OPNsense-Firewall.vmdk`

Bei der späteren Kontrolle wurde eine maximale Größe von 20 GB und eine tatsächliche Dateigröße von ungefähr 2,2 GB angezeigt.

## 7. Ergebnis

- Virtuelle OPNsense-Maschine erstellt.
- CPU und Arbeitsspeicher konfiguriert.
- Virtuelle SCSI-Festplatte eingerichtet.
- Zwei Netzwerkschnittstellen eingerichtet.
- Installations-ISO eingebunden und später getrennt.

**Status:** VM erstellt und Hardwarekonfiguration überprüft
