# Modul 01 – Netzwerk und OPNsense

## 1. Ziel des Moduls

In diesem Modul wird eine virtuelle Netzwerkumgebung mit OPNsense aufgebaut.

Ziel ist es, praktische Kenntnisse in folgenden Bereichen zu erwerben:

- Firewall-Konfiguration
- WAN- und LAN-Netzwerke
- Netzwerksegmentierung
- IPv4-Adressierung
- Routing
- Netzwerkdiagnose und Funktionstests

## 2. Verwendete Komponenten

| Komponente | Verwendung |
|---|---|
| VMware Workstation Pro | Virtualisierung |
| OPNsense Community Edition | Firewall und Router |
| VMnet8 (NAT) | Geplantes WAN-Netzwerk |
| VMnet2 (Host-only) | Internes HomeLab-Netzwerk |
| Windows 11 Pro | Host-Betriebssystem |

## 3. Geplante Netzwerkstruktur

Das interne HomeLab-Netzwerk verwendet das IPv4-Netz `10.10.10.0/24`.

| System | Geplante IP-Adresse |
|---|---|
| OPNsense LAN | 10.10.10.1 |
| Windows-Host-Adapter VMnet2 | 10.10.10.2 |
| Ubuntu Server | 10.10.10.10 |
| Windows Server | 10.10.10.20 |

Die endgültige Konfiguration und Überprüfung erfolgen im weiteren Verlauf des Moduls.

## 4. Technische Dokumentation

| Datei | Inhalt |
|---|---|
| [01-Download-und-Integritaetspruefung.md](01-Download-und-Integritaetspruefung.md) | Download und SHA256-Prüfung |
| [02-VMware-Netzwerkkonfiguration.md](02-VMware-Netzwerkkonfiguration.md) | Virtuelle Netzwerke und IP-Adressplan |
| [03-VM-Erstellung.md](03-VM-Erstellung.md) | Erstellung und Hardwarekonfiguration der VM |
| [04-OPNsense-Installation.md](04-OPNsense-Installation.md) | Installationsablauf und Fehlerbehandlung |
| [05-Tests-und-Ergebnisse.md](05-Tests-und-Ergebnisse.md) | Bisherige Prüfungen und offene Funktionstests |

## 5. Aktueller Projektstand

- [x] OPNsense-Installationsmedium heruntergeladen
- [x] SHA256-Prüfsumme erfolgreich überprüft
- [x] VMware-Netzwerke vorbereitet
- [x] Virtuelle OPNsense-Maschine erstellt
- [x] OPNsense auf der virtuellen Festplatte installiert
- [x] Start von der virtuellen Festplatte überprüft
- [x] Root-Anmeldung erfolgreich durchgeführt
- [ ] WAN- und LAN-Schnittstellen endgültig zuordnen und konfigurieren
- [ ] LAN-IP-Adresse einrichten
- [ ] Weboberfläche aufrufen
- [ ] Netzwerk- und Firewall-Funktionstests durchführen

## 6. Nächste Schritte

Als Nächstes werden die Netzwerkschnittstellen der OPNsense-VM überprüft und konfiguriert.

Anschließend wird die LAN-Adresse eingerichtet und der Zugriff auf die Weboberfläche getestet.

**Modulstatus:** Installation abgeschlossen – Netzwerkkonfiguration und Funktionstests offen.