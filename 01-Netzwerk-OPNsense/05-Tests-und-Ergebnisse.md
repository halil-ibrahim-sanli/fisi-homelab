# OPNsense – Tests und Ergebnisse

## 1. Ziel

Dokumentation der bisher durchgeführten Kontrollen und Testergebnisse nach der OPNsense-Installation.

## 2. Bisherige Kontrollen

| Prüfung | Ergebnis | Bemerkung |
|---|---|---|
| Download der OPNsense-ISO | Erfolgreich | ISO-Datei heruntergeladen |
| SHA256-Prüfsumme | Erfolgreich | Offizielle und lokale Prüfsumme stimmen überein |
| Erstellung der virtuellen Maschine | Erfolgreich | VM in VMware erstellt |
| Virtuelle Festplatte | Erfolgreich | 20 GB, SCSI |
| Netzwerkkarten | Konfiguration überprüft | VMnet8 und VMnet2 zugeordnet |
| OPNsense-Installation | Erfolgreich | Installation auf `da0` |
| Start von virtueller Festplatte | Erfolgreich | Root-Anmeldung möglich |
| Geordnetes Herunterfahren | Erfolgreich | VM über `Power off system` heruntergefahren |
| Root-Anmeldung nach Neustart | Erfolgreich | Anmeldung an der OPNsense-Konsole möglich |
| Anzeige der Netzwerkschnittstellen | Teilweise überprüft | LAN: em0 mit 192.168.1.1/24; WAN: em1 ohne angezeigte IPv4-Adresse |
| Vorhandensein von `ifconfig` | Erfolgreich | Datei unter `/sbin/ifconfig` vorhanden |

## 3. Aufgetretener Fehler

Während des Installationsabschlusses traten nach dem Trennen der ISO-Verbindung wiederholt FreeBSD-Meldungen auf:

`vm_fault: pager read error`

Die VM musste über VMware ausgeschaltet werden.

Nach Überprüfung der VM-Konfiguration konnte OPNsense jedoch erfolgreich erneut gestartet werden. Die Anmeldung als `root` war möglich.

Eine eindeutige Ursache für den vorherigen Fehler wurde nicht festgestellt.

## 4. Noch ausstehende Funktionstests

Die folgenden Prüfungen sind noch nicht durchgeführt worden:

- MAC-Adressen der VMware-Netzwerkadapter mit den OPNsense-Schnittstellen em0 und em1 vergleichen und WAN-/LAN-Zuordnung eindeutig überprüfen.
- Konfiguration der OPNsense-LAN-Adresse `10.10.10.1`.
- Überprüfung der Netzwerkverbindung zwischen Windows-Host und OPNsense.
- Erreichbarkeit der OPNsense-Weboberfläche.
- Überprüfung der WAN-Verbindung.
- Ping-Tests und weitere Netzwerktests.
- Überprüfung der Firewall-Regeln.

## 5. Aktueller Systemzustand

| Eigenschaft | Status |
|---|---|
| OPNsense installiert | Ja |
| Root-Anmeldung | Erfolgreich |
| ISO getrennt | Ja |
| WAN/LAN konfiguriert | Noch nicht vollständig |
| LAN-IP eingerichtet | Nein |
| Weboberfläche getestet | Nein |
| VM heruntergefahren | Ja |

## 6. Fazit

Die OPNsense-Installation auf der virtuellen Festplatte wurde erfolgreich abgeschlossen. Ein anschließender Start von der installierten Festplatte und die Root-Anmeldung waren möglich.

Die grundlegende Netzwerkkonfiguration und die Funktionstests stehen noch aus.

**Status:** Installation erfolgreich; Netzwerkkonfiguration und Tests offen.

Bei der ersten Schnittstellenprüfung wurden LAN (`em0`) mit `192.168.1.1/24` und WAN (`em1`) ohne angezeigte IPv4-Adresse festgestellt. Die endgültige Zuordnung der virtuellen Netzwerkadapter steht noch aus.
